# Chạy agent bằng gói Claude subscription từ app riêng (Tauri, Windows): được phép không, làm thế nào?

Ticket: https://github.com/sondoquang/AKS/issues/2
Ngày tra cứu: 2026-12-03. Mọi trích dẫn lấy trực tiếp từ tài liệu chính thức của Anthropic (code.claude.com, platform.claude.com, anthropic.com/legal). Phần **Diễn giải** là suy luận của người viết, không phải lời Anthropic.

---

## TL;DR

- **Được phép rõ ràng:** người dùng tự đăng nhập gói Pro/Max vào **binary Claude Code chưa bị sửa đổi** qua luồng đăng nhập của chính Anthropic. Claude Code có hướng dẫn chính thức để chạy nó từ script (`claude -p`, `claude setup-token` cho "CI pipelines and scripts").
- **Bị cấm rõ ràng:** app bên thứ ba **cung cấp đăng nhập Claude.ai**, **chuyển request qua credential của gói Free/Pro/Max/Ultra thay cho người dùng của app**, hoặc **thu thập, lưu trữ hay làm trung gian cho credential/session token của Claude.ai**. Gọi thẳng Messages API bằng OAuth token của gói, proxy hay bán lại cũng bị cấm.
- **Vùng xám:** Agent SDK chạy bằng đăng nhập subscription. Trang SDK yêu cầu "third party developers" dùng API key nếu chưa được duyệt. Trang Legal lại có câu "Advertised usage limits for Pro, Max, and Ultra plans assume ordinary, individual usage of Claude Code **and the Agent SDK**".
- **Với app cá nhân một người dùng:** cách an toàn nhất là **spawn CLI `claude` chính thức** (headless, `stream-json`). App **không bao giờ đọc hay lưu token**, mà để CLI dùng phiên đăng nhập của chính nó. Dự phòng dễ nhất là **chính CLI đó với `ANTHROPIC_API_KEY`**, gần như không phải viết lại gì.

---

## 1. Điều khoản: cách nào được phép, cách nào bị cấm

### 1.1 Các trích dẫn gốc

**Trang Legal and compliance của Claude Code** (https://code.claude.com/docs/en/legal-and-compliance):

- Phạm vi điều khoản: Consumer Terms áp dụng "for Free, Pro, Max, and Ultra users"; Commercial Terms áp dụng "for Team, Enterprise, and Claude API users".
- Mục *Acceptable use*: "Advertised usage limits for Pro, Max, and Ultra plans assume ordinary, individual usage of Claude Code and the Agent SDK."
- Mục *Authentication and credential use*:
  - "**OAuth authentication** is intended exclusively for purchasers of Claude Free, Pro, Max, Ultra, Team, and Enterprise subscription plans and is designed to support ordinary use of Claude Code and other native Anthropic applications."
  - "**Developers** building products or services that interact with Claude's capabilities, including those using the Agent SDK, should use API key authentication through Claude Console or a supported cloud provider. Anthropic does not permit third-party developers to offer Claude.ai login into their own applications, or to route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users. Moreover, developers may not collect, store, or intermediate Claude.ai credentials or session tokens — sign-in to a Claude account must complete through Anthropic's own flow."
  - "...Nor does it prevent an end user from signing in to the unmodified Claude Code binary with their own Claude subscription..."
  - "Anthropic reserves the right to take measures to enforce these restrictions and may do so without prior notice."
- Mục *Can customers offer Claude Code in their products?*: "The Claude Code binary must not be modified ... customers may not remove, disable, or restrict any authentication method built into it."

**Agent SDK overview và Quickstart** (https://code.claude.com/docs/en/agent-sdk/overview, https://code.claude.com/docs/en/agent-sdk/quickstart):
- "Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits for their products, including agents built on the Claude Agent SDK. Use the API key authentication methods described in the Quickstart instead."
- "Use of the Claude Agent SDK is governed by Anthropic's Commercial Terms of Service..."

**Consumer Terms**, có hiệu lực từ Oct 8, 2025 (https://www.anthropic.com/legal/consumer-terms), mục 3, cấm: "Except when you are accessing our Services via an Anthropic API Key or where we otherwise explicitly permit it, to access the Services through automated or non-human means, whether through a bot, script, or otherwise." Mục 2 thêm: "You may not share your Account login information, Anthropic API key, or Account credentials with anyone else."

**Usage Policy** (https://www.anthropic.com/legal/aup), mục *Do Not Abuse Our Platform*, cấm: "Resell, proxy, or otherwise provide access to Claude through unauthorized means" và "services that route requests through consumer subscriptions".

**Authentication** (https://code.claude.com/docs/en/authentication): `claude setup-token` tạo "a one-year OAuth token ... For CI pipelines, scripts, or other environments where interactive browser login isn't available". Token này "authenticates with your Claude subscription and requires a Pro, Max, Ultra, Team, or Enterprise plan".

### 1.2 Bảng kết luận cho app cá nhân, một người dùng

| Cách | Trạng thái | Căn cứ |
|---|---|---|
| **(a)** App spawn `claude -p` chính thức, chưa sửa đổi. Người dùng tự `claude auth login` qua trình duyệt. App không đụng tới token | **Được phép (rủi ro thấp nhất)**. Đây là người dùng cuối đăng nhập vào binary chưa sửa đổi bằng gói của chính mình. Anthropic cũng có tài liệu chính thức cho việc chạy `-p` từ script | Legal ("Nor does it prevent an end user from signing in to the unmodified Claude Code binary..."), headless docs, mục "explicitly permit" trong Consumer Terms |
| (a') Như (a) nhưng dùng `CLAUDE_CODE_OAUTH_TOKEN` từ `claude setup-token` | Được tài liệu hóa cho "scripts". Tuy vậy, nếu **app tự lưu** token thì dễ chạm điều cấm "collect, store ... session tokens". Nên ưu tiên để CLI tự giữ phiên đăng nhập | Authentication, Legal |
| **(b)** Agent SDK (TS/Python) dùng phiên đăng nhập subscription | **Vùng xám.** SDK chạy chính binary Claude Code, và trang Legal có nhắc tới Agent SDK trong ngữ cảnh hạn mức gói Pro/Max. Nhưng trang SDK nói rõ rằng "third party developers" phải dùng API key nếu chưa được duyệt. Với app chỉ dùng cho chính mình thì có thể lập luận được, nhưng chưa có câu nào cho phép tường minh | SDK overview, Legal |
| Phát hành app cho người khác mà vẫn dùng đăng nhập Claude.ai (dù mỗi người tự đăng nhập) | **Cấm nếu app tự cung cấp đăng nhập** ("offer Claude.ai login into their own applications"). Chỉ chấp nhận được nếu mỗi người dùng tự cài và tự đăng nhập Claude Code chính thức | Legal |
| Lấy OAuth token (ví dụ đọc file credentials của Claude Code) rồi gọi thẳng `api.anthropic.com` hoặc dựng proxy | **Cấm** | Legal ("collect, store, or intermediate"), AUP ("route requests through consumer subscriptions"), Consumer Terms mục 3 |
| Chia sẻ tài khoản hay token cho người khác | **Cấm** | Consumer Terms mục 2 |
| Dùng API key (Console) | **Được phép**, theo Commercial Terms | Legal, SDK Quickstart |

**Diễn giải:** Anthropic không có câu nào ghi đích danh "app desktop cá nhân làm frontend cho `claude -p` thì được phép". Câu trả lời trên dựa vào ba điều: binary chưa bị sửa đổi, đăng nhập qua luồng của Anthropic, và mục đích sử dụng cá nhân, thông thường. Anthropic "may enforce without prior notice". Nếu muốn chắc chắn, hỏi Anthropic qua link "contact sales" trên trang Legal.

---

## 2. Kỹ thuật cho cách (a): spawn Claude Code CLI headless

Nguồn chính: https://code.claude.com/docs/en/headless, https://code.claude.com/docs/en/cli-reference

### 2.1 Xác thực và bẫy biến môi trường
- Thứ tự ưu tiên credential (https://code.claude.com/docs/en/authentication#authentication-precedence): Bedrock/Vertex/Foundry → `ANTHROPIC_AUTH_TOKEN` → **`ANTHROPIC_API_KEY`** → `apiKeyHelper` → `CLAUDE_CODE_OAUTH_TOKEN` → profile → **subscription OAuth từ `/login`**.
- Tài liệu nói rõ: "In non-interactive mode (`-p`), the key is always used when present." **Hệ quả:** ở chế độ subscription, app phải **xóa `ANTHROPIC_API_KEY`** khỏi env của tiến trình con. Ở chế độ dự phòng thì đặt biến này vào.
- **Không dùng `--bare`** ở chế độ subscription: "In bare mode, Claude Code never reads OAuth credentials or the system keychain" (headless).
- Kiểm tra trạng thái đăng nhập bằng `claude auth status`. Lệnh này trả JSON, `authMethod` là một trong `claude.ai`, `oauth_token`, `api_key`, ..., exit code 0 nếu đã đăng nhập (cli-reference).
- Mỗi tài khoản hoặc cấu hình riêng có thể dùng `CLAUDE_CONFIG_DIR` (authentication).

### 2.2 Cấu hình theo từng lần gọi hoặc từng Project
| Nhu cầu | Cờ CLI | Ghi chú/nguồn |
|---|---|---|
| Thư mục làm việc | Đặt `cwd` của tiến trình con bằng thư mục Project | Không có `--add-dir` thì quyền file mặc định theo cwd (SDK quickstart: "access to files in that directory and its subdirectories by default") |
| Thư mục bổ sung | `--add-dir <path>` | Chỉ cấp quyền đọc/ghi file, phần lớn cấu hình `.claude/` trong thư mục đó không được nạp. Không nhận network path dạng `\\server\share` (cli-reference) |
| **Skills** | Đặt `SKILL.md` ở `<project>/.claude/skills/<name>/SKILL.md` (project) hoặc `~/.claude/skills/` (user). Nạp có chọn lọc bằng `--setting-sources user,project` | Không có `--bare` thì `-p` tự khám phá skills như phiên interactive (headless). Có thể đóng gói skills, hooks, MCP thành plugin rồi nạp bằng `--plugin-dir` (cli-reference). Danh sách skills đã nạp có trong sự kiện `system/init` |
| **MCP servers** | `--mcp-config <file-or-json>` + `--strict-mcp-config` | `--strict-mcp-config` bỏ qua `.mcp.json` và `~/.claude.json`, chỉ dùng cấu hình truyền vào, nên phù hợp để cấu hình riêng cho từng Project. Kiểm tra `mcp_servers` và `mcp_server_errors` trong `system/init` (headless) |
| Tool được phép | `--tools "Read,Grep,Glob"` (giới hạn bộ tool built-in), `--allowedTools` (tự duyệt), `--disallowedTools` (luật deny, ví dụ `"mcp__*"`, `"Bash(rm *)"`) | cli-reference. `--tools` không ảnh hưởng tới MCP tools |
| Chế độ quyền | `--permission-mode` (`default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`) | Từ v2.1.302, `-p` mặc định chạy ở Manual mode. Khi đó "a call that needs approval is denied unless something approves it, such as a `PermissionRequest` hook or a `--permission-prompt-tool`" (headless) |
| Settings và hook riêng cho từng lần gọi | `--settings <file-or-json>` | Phần lớn danh sách được gộp với file settings (cli-reference) |
| System prompt | `--append-system-prompt`, `--append-system-prompt-file` | headless |
| Model và giới hạn | `--model`, `--fallback-model`, `--max-turns`, `--max-budget-usd` | cli-reference |

**Cảnh báo bảo mật** (headless): "Without `--bare`, a `-p` session runs the hooks in a project's `.claude/settings.json` and connects the servers in its `.mcp.json`, even in a folder you've never trusted." Nếu thư mục Project chứa tài liệu tải từ ngoài về, nên dùng `--strict-mcp-config` và giới hạn `--setting-sources`.

### 2.3 Streaming về UI
- `claude -p "<prompt>" --output-format stream-json --verbose --include-partial-messages`: mỗi dòng là một JSON (NDJSON). Text delta nằm ở `type=="stream_event"` với `event.delta.type=="text_delta"` (headless, mục *Stream responses*).
- Các sự kiện hữu ích: `system/init` (model, tools, MCP, skills), `system/api_retry` (có `error`: `rate_limit`, `authentication_failed`...), `result` (kết quả, `session_id`, chi phí ước tính). Tài liệu khuyên tìm `result` theo `type`, vì có thể có lượt tiếp theo sau nó (headless).
- Phiên sống lâu, nhiều lượt trong một tiến trình: `--input-format stream-json --output-format stream-json --verbose` (cli-reference).
- Phía Tauri: dùng `tauri-plugin-shell` hoặc `std::process::Command` để đọc stdout theo từng dòng rồi emit event về webview. (Đây là thiết kế đề xuất, không phải tài liệu Anthropic.)

### 2.4 Tiếp tục phiên
- `--resume <session_id>` (hoặc đường dẫn tuyệt đối tới file `.jsonl`), `--continue` (phiên gần nhất trong thư mục), `--session-id <uuid>` (tự gán ID trước), `--fork-session` (rẽ nhánh). Lấy `session_id` từ output `json` hoặc từ `result` (headless, mục *Continue conversations*; cli-reference).
- Transcript lưu ở `~/.claude/projects/<encoded-cwd>/*.jsonl` (https://code.claude.com/docs/en/agent-sdk/sessions). Session ID có thể được tìm thấy ở bất kỳ project nào trên máy (headless).
- Không muốn lưu xuống đĩa thì dùng `--no-session-persistence` (cli-reference).

### 2.5 Chặn hoặc duyệt tool ghi ra ngoài trước khi thực thi
Thứ tự đánh giá quyền (https://code.claude.com/docs/en/agent-sdk/permissions): **Hooks → Deny rules → Ask rules → Permission mode → Allow rules → callback/prompt**. Deny rule thắng cả `bypassPermissions` lẫn hook trả về `allow`.
Có ba cơ chế cho CLI:
1. **Luật tĩnh:** `--disallowedTools "Write" "Edit" "Bash"` hoặc chỉ cấp `--tools "Read,Grep,Glob"`. Cách này chặn cứng, không cần hỏi.
2. **`--permission-prompt-tool mcp__<server>__<tool>`:** CLI gọi một MCP tool (do app cung cấp, ví dụ một MCP server stdio nhỏ hoặc HTTP localhost chạy trong Tauri) mỗi khi cần duyệt. App hiện hộp thoại rồi trả allow/deny. Lưu ý: tool này "can't approve an MCP tool marked as requiring user interaction" (cli-reference).
3. **Hooks `PreToolUse` / `PermissionRequest`** khai báo trong `--settings` (hook dạng command). `PreToolUse` có thể allow, deny hoặc sửa input. Hook không chạy khi dùng `--bare` (headless). Hook `allow` không bỏ qua được deny/ask rules và không duyệt được `rm` trên critical path (agent-sdk/permissions).

### 2.6 Windows
- Hỗ trợ native trên "Windows 10 1809+ or Windows Server 2019+", shell có thể là PowerShell hoặc CMD. Git for Windows là tùy chọn: thiếu nó thì "Claude Code uses PowerShell as the shell tool instead". **Sandboxing không hỗ trợ trên native Windows** (chỉ có trên WSL 2) (https://code.claude.com/docs/en/setup).
- Dừng tiến trình: tài liệu mô tả SIGTERM (exit 143, lượt đang chạy bị bỏ dở) và khuyên gửi SIGINT hoặc `interrupt()` của SDK để kết thúc lượt cho sạch (headless). Windows không có SIGTERM/SIGINT theo kiểu POSIX. **Diễn giải:** nếu dùng CLI trực tiếp, nên dùng `--input-format stream-json` và đóng stdin để kết thúc êm, thay vì kill tiến trình.
- Với stdio MCP server trên Windows, Claude Code "closes the server's stdin, then ends the server's process tree if the process is still running 300 milliseconds later" (https://code.claude.com/docs/en/mcp).
- Ví dụ trong tài liệu dùng dấu nháy kép escape "to keep the script portable to Windows" (headless). Khi spawn từ Rust, truyền args dạng mảng là đủ, không cần qua shell.

---

## 3. Cách (b): Claude Agent SDK, nếu chấp nhận vùng xám hoặc dùng với API key

- SDK có cho TypeScript (`@anthropic-ai/claude-agent-sdk`) và Python (`claude-agent-sdk`). Không có SDK cho Rust. Tài liệu chỉ cách thay thế: "To drive the same agent loop from a language other than Python or TypeScript, run the CLI as a subprocess with the `-p` flag" (agent-sdk/overview). Vì vậy app Tauri phải chạy SDK trong một **Node/Python sidecar**.
- SDK "bundle a native Claude Code binary", hoặc dùng `pathToClaudeCodeExecutable` (agent-sdk/quickstart). Về bản chất SDK vẫn chạy CLI.
- SDK hơn CLI ở các điểm:
  - **`canUseTool` callback** để duyệt tool trong vòng lặp, chờ vô thời hạn. Nếu cần thoát tiến trình thì có `PreToolUse` hook với quyết định `defer` (https://code.claude.com/docs/en/agent-sdk/user-input).
  - Hook callback viết bằng code (https://code.claude.com/docs/en/agent-sdk/hooks).
  - `options.skills` nhận danh sách skill, `"all"` hoặc `[]`, cùng `settingSources` và `cwd` (https://code.claude.com/docs/en/agent-sdk/skills, https://code.claude.com/docs/en/agent-sdk/claude-code-features).
  - `mcpServers` hỗ trợ stdio, HTTP, SSE và in-process SDK server (https://code.claude.com/docs/en/agent-sdk/mcp).
  - `includePartialMessages` để stream (https://code.claude.com/docs/en/agent-sdk/streaming-output).
  - `resume`, `continue`, `fork`, `persistSession:false` (agent-sdk/sessions).
- Bỏ `settingSources` thì SDK nạp như CLI (`["user","project","local"]`). Truyền `[]` để cô lập (agent-sdk/claude-code-features).

---

## 4. Chênh lệch khi chuyển sang dự phòng API key

### 4.1 Dự phòng "rẻ": giữ nguyên CLI/SDK, chỉ đổi credential
Đặt `ANTHROPIC_API_KEY` trong env của tiến trình con là đủ, vì key có ưu tiên cao hơn OAuth và luôn được dùng ở `-p` (authentication). Skills, MCP local, hooks, sessions, streaming **giữ nguyên**. Chi phí tính theo Console. `--output-format json` có `total_cost_usd` (ước tính phía client), và `--max-budget-usd` dùng để chặn trần chi phí (headless, cli-reference). **Không phải làm lại gì.**

### 4.2 Dự phòng "thuần API": Messages API + tool use + MCP connector
Đây là cách bỏ hẳn phụ thuộc vào Claude Code. App phải tự làm các phần sau:
| Tính năng | Claude Code/SDK có sẵn | Messages API phải tự làm |
|---|---|---|
| Vòng lặp agent | Có sẵn | Tự lặp: nhận `tool_use`, chạy tool, gửi `tool_result`. Client tools do app thực thi, server tools (ví dụ web search) do Anthropic chạy (https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) |
| Tool file (Read/Edit/Grep...) | Built-in | Tự định nghĩa `input_schema` và tự hiện thực trong Rust |
| Quyền và duyệt | Rules, hooks, `canUseTool` | Tự chặn trước khi thực thi, vì app chạy tool nên app giữ quyền quyết định |
| Phiên và resume | File `.jsonl`, `--resume` | Tự lưu lịch sử messages. Tự xử lý compaction/context |
| Streaming | NDJSON | Tự parse SSE của Messages API |
| **MCP** | Hỗ trợ stdio/HTTP/SSE local | **MCP connector** (beta, header `mcp-client-2025-11-20`/`mcp-client-2026-09-15`): "only tool calls are currently supported", "The server must be publicly exposed through HTTP ... Local STDIO servers cannot be connected directly", ZDR "not-eligible" (https://platform.claude.com/docs/en/agents-and-tools/mcp-connector). Với server local thì app phải tự làm MCP client. Anthropic SDK (Python/TS) có "client-side MCP helpers" (cùng trang) |
| **Skills** | `SKILL.md` trên đĩa local | Skills qua API **bắt buộc có code execution tool** (`code_execution_20250825`), phải upload lên `POST /v1/skills` và khai báo trong `container.skills`, tối đa 20 skills mỗi request, ZDR not-eligible. Skill chạy trong container của Anthropic, không thấy file local (https://platform.claude.com/docs/en/build-with-claude/skills-guide). Cách khác là tự nhúng nội dung SKILL.md vào system prompt (đề xuất, không phải tài liệu) |

---

## Khuyến nghị

1. **Engine chính:** Tauri spawn CLI `claude` chính thức, chưa sửa đổi, với `-p --output-format stream-json --verbose --include-partial-messages` (hoặc `--input-format stream-json` cho phiên dài). Đặt `cwd` bằng thư mục Project, dùng `--setting-sources project`, `--mcp-config <per-project.json> --strict-mcp-config`, `--tools`/`--disallowedTools` cho từng Project, và lưu `session_id` để `--resume`.
2. **Đăng nhập:** chỉ hướng người dùng chạy `claude auth login` (luồng của Anthropic). App **không đọc, không lưu, không chuyển tiếp** token, và không dùng token để gọi API trực tiếp. Dùng `claude auth status` để kiểm tra. Không phát hành app cho người khác ở chế độ subscription.
3. **Duyệt ghi:** mặc định chỉ cấp quyền đọc. Tool ghi đi qua `--permission-prompt-tool` (một MCP tool do app cung cấp, hiện hộp thoại) hoặc hook `PreToolUse` trong `--settings`. Dùng deny rules cho những thứ tuyệt đối cấm.
4. **Dự phòng:** cùng CLI đó, chỉ thêm `ANTHROPIC_API_KEY` cộng `--max-budget-usd`. Ở chế độ subscription thì nhớ **xóa** biến này khỏi env. Chỉ viết đường Messages API thuần nếu thật sự cần bỏ Claude Code, và khi đó phải tính công làm lại vòng lặp agent, tools, MCP client và skills.
5. **Windows:** cài Git for Windows để có Bash tool. Native Windows không có sandbox. Kết thúc lượt bằng cách đóng stdin hoặc gửi interrupt thay vì kill. Agent SDK chỉ đáng dùng (qua Node sidecar) khi cần `canUseTool` hoặc hook dạng callback, và nên dùng nó với API key để tránh vùng xám.
6. Nếu cần chắc chắn về pháp lý, hỏi Anthropic qua kênh "contact sales" ghi trên trang Legal and compliance.
