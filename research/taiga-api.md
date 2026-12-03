# Taiga API & MCP sẵn có cho luồng báo cáo hằng ngày

Ticket: https://github.com/sondoquang/AKS/issues/3 · Ngày nghiên cứu: 2026-12-03
Bối cảnh: Taiga tự host, app desktop Tauri (Rust) cá nhân trên Windows 11, một người dùng.

Nguồn chính: tài liệu API chính thức (https://docs.taiga.io/api.html) và mã nguồn backend chính thức `taigaio/taiga-back` (MPL-2.0, không archived, commit mới nhất 2026-12-02, tag mới nhất `6.10.2`; https://github.com/taigaio/taiga-back). Lưu ý: tài liệu API được viết cho Taiga 6 và một số chi tiết (filter ngày, `?type=comment`) chỉ có trong source, không có trong docs; chỗ nào lấy từ source đều ghi link file.

---

## 1. Xác thực (auth)

### 1.1 Standard token (Bearer) — cách nên dùng
- Đăng nhập: `POST {BASE}/api/v1/auth` body `{"type":"normal","username":"<username hoặc email>","password":"..."}` → `200` + *user auth detail* chứa `auth_token` và `refresh`. (https://docs.taiga.io/api.html §3.1 Normal login, §47.7 User authentication-detail)
- Gửi kèm mọi request: header `Authorization: Bearer ${AUTH_TOKEN}`. (https://docs.taiga.io/api.html §1.1.1)
- Token có hạn: "This token has an expiration time so you must update it with a refresh API call." (https://docs.taiga.io/api.html §1.1.1)
- Refresh: `POST /api/v1/auth/refresh` body `{"refresh":"<refresh token>"}` → trả về `{auth_token, refresh}` mới. (https://docs.taiga.io/api.html §3.3, §47.8)
- Thời hạn mặc định (backend dùng SimpleJWT): `ACCESS_TOKEN_LIFETIME = 24h`, `REFRESH_TOKEN_LIFETIME = 8 days` (https://github.com/taigaio/taiga-back/blob/main/settings/common.py). Admin tự host có thể đổi trong settings, nên app phải xử lý 401 → refresh → nếu refresh fail thì đăng nhập lại.
- Nếu công ty dùng LDAP: login vẫn qua `/api/v1/auth` nhưng `type` khác `normal` (ví dụ `ldap`, cần plugin LDAP phía server). Bằng chứng gián tiếp: MCP `pytaiga-mcp` có biến `TAIGA_AUTH_TYPE: normal | ldap` (https://github.com/talhaorak/pytaiga-mcp). Cần hỏi admin xem instance dùng kiểu nào.
- **Không có Personal Access Token** kiểu GitHub trong API chính thức; chỉ có (a) login token + refresh, (b) Application token (dưới đây). (https://docs.taiga.io/api.html §1.1, §2.1–2.3)

### 1.2 Application token
- Header `Authorization: Application ${AUTH_TOKEN}`; gắn với một user + một Application. Application phải được tạo trước qua **Django admin** của instance ("They can be manually created via the django ADMIN or programatically created via API"). Luồng: `GET /applications/{appId}/token` → `POST /application-tokens/authorize` → `POST /application-tokens/validate` → trả `cyphered_token` (JWE) phải giải mã bằng key của application. (https://docs.taiga.io/api.html §1.1.2, §4, §5)
- Thực tế: cần quyền admin để tạo Application → với người dùng thường ở công ty, khó dùng. Dùng Bearer + refresh là đường chính.

### 1.3 Gợi ý cho Tauri
- Lưu `refresh` (và có thể password, tùy chọn) trong Windows Credential Manager (crate `keyring`), không lưu file thường. Không có PAT nên muốn "đăng nhập một lần" thì cần refresh token sống 8 ngày, hết hạn thì hỏi lại password (hoặc lưu password trong keyring để tự login).

### 1.4 Quy ước chung của API
- **OCC**: mọi request sửa phải gửi `version` hiện tại của object; sai version mà đụng cùng field → bị từ chối. (https://docs.taiga.io/api.html §1.2)
- **Phân trang**: mặc định có phân trang, header `x-pagination-*`; tắt bằng header `x-disable-pagination: True`. (https://docs.taiga.io/api.html §1.3) Mặc định `PAGINATE_BY=30`, `page_size` tối đa 1000 (https://github.com/taigaio/taiga-back/blob/main/settings/common.py).
- **Throttling**: nếu admin bật thì nhận `429` (https://docs.taiga.io/api.html §1.5); mặc định các rate đọc/ghi là `None` (không giới hạn) (https://github.com/taigaio/taiga-back/blob/main/settings/common.py).
- Ngôn ngữ phản hồi: header `Accept-Language` (https://docs.taiga.io/api.html §1.4).

---

## 2. Endpoint cho luồng báo cáo hằng ngày

Tất cả dưới `{BASE}/api/v1`.

| Nhu cầu | Endpoint | Nguồn |
|---|---|---|
| Biết "tôi" là ai (lấy user id) | `GET /users/me` | https://docs.taiga.io/api.html §37.3 |
| Project tôi tham gia | `GET /projects?member={myId}` | https://docs.taiga.io/api.html §10.1 |
| Sprint đang chạy | `GET /milestones?project={pid}&closed=false` rồi chọn milestone có `estimated_start <= hôm nay <= estimated_finish` (field `closed`, `estimated_start`, `estimated_finish`) | https://docs.taiga.io/api.html §13.1, §48.11 |
| User story giao cho tôi trong sprint | `GET /userstories?project={pid}&milestone={mid}&assigned_to={myId}` (có thêm `status__is_closed`, `assigned_users`) | https://docs.taiga.io/api.html §18.1; filter `AssignedUsersFilter` trong https://github.com/taigaio/taiga-back/blob/main/taiga/projects/userstories/api.py |
| Task giao cho tôi trong sprint | `GET /tasks?project={pid}&milestone={mid}&assigned_to={myId}` (+ `status__is_closed=false`) | https://docs.taiga.io/api.html §23.1 |
| Danh sách trạng thái hợp lệ | `GET /task-statuses?project={pid}`, `GET /userstory-statuses?project={pid}` | https://docs.taiga.io/api.html §24.1, §19.1 |
| Đổi trạng thái | `PATCH /tasks/{id}` hoặc `PATCH /userstories/{id}` body `{"status": <statusId>, "version": <v>}` | https://docs.taiga.io/api.html §23.5, §18.5, §1.2 |
| Comment | Cùng `PATCH /tasks/{id}` (hoặc userstories/issues) với field `"comment": "..."` + `version`. Backend đọc `request.DATA.get("comment")` và ghi vào history khi save | https://github.com/taigaio/taiga-back/blob/main/taiga/projects/history/mixins.py (`persist_history_snapshot`) |
| Đọc comment | `GET /history/task/{id}?type=comment` | https://github.com/taigaio/taiga-back/blob/main/taiga/projects/history/api.py (`retrieve`) |
| Sửa/xóa comment | `POST /history/{type}/{id}/edit_comment?id={entryId}`, `.../delete_comment?id=...` | https://docs.taiga.io/api.html §36.3–36.4 |
| Lịch sử thay đổi 1 item | `GET /history/{userstory|task|issue|wiki}/{id}` (`?type=activity` chỉ lấy thay đổi, `?type=comment` chỉ comment; sắp xếp `-created_at`) | https://docs.taiga.io/api.html §36.1; https://github.com/taigaio/taiga-back/blob/main/taiga/projects/history/api.py |
| "Hôm nay tôi đã làm gì" (gộp mọi project) | `GET /timeline/user/{myId}` — "returns only actions directly executed by the specified user"; mỗi entry có `created`, `event_type`, `data.values_diff`, `data.comment`, `data.userstory/task`, `data.project`. Kết quả sắp xếp `-created` → đọc từng trang tới khi `created` < 00:00 hôm nay. Thêm `?only_relevant=1` để bỏ entry thay đổi rỗng | https://docs.taiga.io/api.html §42.1, §48.67; https://github.com/taigaio/taiga-back/blob/main/taiga/timeline/api.py, https://github.com/taigaio/taiga-back/blob/main/taiga/timeline/service.py |
| Lọc item thay đổi trong ngày | `GET /tasks?assigned_to={me}&modified_date__gte=YYYY-MM-DD` (toán tử `lt/gt/lte/gte`, có cho `created_date`, `modified_date`, `finished_date`) | https://github.com/taigaio/taiga-back/blob/main/taiga/base/filters.py (`BaseCompareFilter`, `ModifiedDateFilter`), https://github.com/taigaio/taiga-back/blob/main/taiga/projects/tasks/api.py |

Lưu ý: timeline API **không có tham số lọc theo ngày** (chỉ phân trang) — phải lọc phía client (https://github.com/taigaio/taiga-back/blob/main/taiga/timeline/api.py). Filter `modified_date__gte` không có trong docs chính thức, chỉ thấy trong source → nên test trên instance thật (version Taiga của công ty có thể cũ hơn).

### 2.1 Ghi thời gian / estimate
- **Taiga core không có time tracking** (không có resource time-entry/worklog nào trong danh sách endpoint; https://docs.taiga.io/api.html §2 Endpoints Summary).
- Estimate có sẵn: **points** của user story (`/points`, field `points` khi tạo US) và `total_points`/`closed_points` ở sprint. (https://docs.taiga.io/api.html §20, §18.2, §48.11) Task không có field giờ ước lượng; có `due_date` (https://docs.taiga.io/api.html §48.35 ví dụ task detail).
- Cách thay thế: **custom attribute** cho task/US (kiểu `text, multiline, richtext, date, url, dropdown, checkbox, number`) — ví dụ admin project tạo attribute "Giờ thực tế" kiểu `number`, rồi ghi qua `PATCH /tasks/custom-attributes-values/{taskId}` với `attributes_values` + `version`. (https://docs.taiga.io/api.html §2.24 bảng endpoint `/api/v1/tasks/custom-attributes-values/{taskId}` GET/PUT/PATCH, §25; tên field `attributes_values`: https://github.com/taigaio/taiga-back/blob/main/taiga/projects/custom_attributes/serializers.py — lưu ý ví dụ curl ở docs §26.2 bị sai, trỏ nhầm sang `/task-custom-attributes/1`; kiểu: https://github.com/taigaio/taiga-back/blob/main/taiga/projects/custom_attributes/choices.py). Cần admin project tạo attribute trước.
- Cẩn thận: MCP `negoro26/mcp-taiga` có "time logging" nhưng là qua "pmdashboard Activity API" — **không phải Taiga core** (https://github.com/negoro26/mcp-taiga README).

---

## 3. MCP server Taiga hiện có

Không có MCP chính thức từ Taiga (tìm trong org `taigaio` không có repo MCP; `gh search repos mcp --owner taigaio` trả rỗng). Tất cả đều là cộng đồng. Số liệu lấy qua GitHub API ngày 2026-12-03.

| Repo | Ngôn ngữ | License | Sao / commit | Push gần nhất | Auth | Ghi chú |
|---|---|---|---|---|---|---|
| [talhaorak/pytaiga-mcp](https://github.com/talhaorak/pytaiga-mcp) | Python ≥3.12 | MIT | 40★, 25 fork, ~81 commit | 2026-12-02 | username/password (env), `normal`/`ldap` | Phổ biến nhất. ~60 tool: CRUD US/task/issue/epic/milestone, `add_comment`, `list_comments`, `get_user_timeline`, `get_project_timeline`, `assign_task_to_user`… stdio/SSE. Phụ thuộc `pytaigaclient` cài từ git (không pin version). |
| [negoro26/mcp-taiga](https://github.com/negoro26/mcp-taiga) | TypeScript | MIT | 3★, ~74 commit | 2026-12-02 | username/password, tự retry 401 | 7 tool gộp (projects, work, sprints, comments, attachments, wiki, activity); `me` làm member; `TAIGA_READONLY=1`; guard không sửa item của người khác; stdio, npx. Activity/time log cần API ngoài core. |
| [kiet0807/taiga-mcp](https://github.com/kiet0807/taiga-mcp) | TypeScript | MIT | 1★, ~32 commit | 2026-11-20 | password (local) hoặc OAuth (hosted) | Thiết kế sát nhu cầu báo cáo: `list_sprints` (sprint chạy hôm nay), `assigned_to_me`, `list_activity` theo người/ngày, read-only mặc định, không bao giờ xóa; UI đăng nhập có tiếng Việt. Rất mới (tạo 2026-11-13). |
| [OFFSET3/taiga-mcp](https://github.com/OFFSET3/taiga-mcp) | Python | **không có license** | 15★, ~25 commit | 2026-09-01 | service account username/password | Hướng ChatGPT (SSE/Streamable HTTP), có OCC. Không license → không dùng lại hợp pháp. |
| [greddy7574/taigaMcpServer](https://github.com/greddy7574/taigaMcpServer) | JavaScript | "Other"/NOASSERTION | 7★, ~88 commit | 2026-01-19 | username/password | Có comment CRUD, query ngày (today, last_week). License không rõ, ~11 tháng không push. |
| [illodev/taiga-mcp](https://github.com/illodev/taiga-mcp) | TypeScript | không có | 8★, 4 commit | 2026-03-26 | — | Bỏ ngang. |
| [adriapedralbes/mcpTAIGA](https://github.com/adriapedralbes/mcpTAIGA) | JavaScript | không có | 9★, 5 commit | 2025-04-04 | — | Bỏ ngang. |

Nhận xét chung (từ README các repo trên):
- Tất cả đều login bằng **username/password qua env var** (không có PAT), tức là cùng cơ chế §1.1.
- Đều là project cá nhân, ít sao, bus factor = 1; repo có `updatedAt` mới nhưng nhiều repo ít commit thật.
- Đều chạy bằng Node/Python → app Tauri sẽ phải ship thêm runtime (Python 3.12 hoặc Node) nếu nhúng MCP.

---

## 4. Dùng lại hay tự viết?

- Luồng báo cáo chỉ cần **~8 call**: `users/me`, `projects?member`, `milestones?closed=false`, `userstories/tasks?assigned_to&milestone`, `*-statuses`, `PATCH` (status/comment + version), `history/{type}/{id}`, `timeline/user/{me}`. Với Rust (`reqwest` + `serde`) đây là một client mỏng vài trăm dòng; không cần MCP để gọi API.
- MCP chỉ có ích nếu muốn **Claude tự gọi tool** (Claude Desktop/Claude Code dùng gói Pro/Max). Khi đó có thể dùng ngay `pytaiga-mcp` (MIT, bảo trì tốt nhất) hoặc `negoro26/mcp-taiga`/`kiet0807/taiga-mcp` (MIT, TS, có guard read-only) — cấu hình `TAIGA_API_URL=https://<host>/api/v1`.
- Nếu app gọi Claude qua API key (fallback), tool-use có thể định nghĩa thẳng trong Rust, không cần MCP process riêng.

---

## Khuyến nghị

1. **Auth**: dùng `POST /api/v1/auth` (type `normal`, hoặc `ldap` nếu công ty dùng LDAP — hỏi admin) → lưu `refresh` trong Windows Credential Manager; tự refresh khi gặp 401 (access 24h, refresh 8 ngày theo mặc định). Bỏ qua Application token (cần Django admin).
2. **Tự viết client Rust mỏng** trong Tauri cho các endpoint §2; báo cáo "hôm nay" = `GET /timeline/user/{me}` (đọc đến hết hôm nay) + bổ sung `GET /tasks|userstories?assigned_to={me}&modified_date__gte=<today>`; luôn gửi `version` khi PATCH.
3. **Thời gian**: Taiga không có time tracking; nếu cần, nhờ admin project tạo custom attribute kiểu `number` ("Giờ") và ghi qua `custom-attributes-values`; không phụ thuộc vào "time logging" của các MCP bên ngoài.
4. **MCP**: không cần cho app; nếu muốn dùng thêm trong Claude Desktop/Code, chọn `talhaorak/pytaiga-mcp` (MIT, nhiều người dùng nhất, còn bảo trì) hoặc `negoro26/mcp-taiga` (MIT, TS, có read-only) — chạy read-only trước. Tránh repo không có license (OFFSET3, illodev, adriapedralbes).
5. **Việc cần kiểm tra trên instance thật**: version Taiga (filter `modified_date__gte` và `?type=comment` lấy từ source mới nhất), có LDAP/SSO không, có bật throttling không, và `ACCESS_TOKEN_LIFETIME` admin đặt bao nhiêu.
