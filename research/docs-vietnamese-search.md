# Nghiên cứu: Chuyển tài liệu sang text & tìm kiếm tiếng Việt (~1000 tài liệu)

Ticket: https://github.com/sondoquang/AKS/issues/4 · Ngày tra cứu: 2026-12-03
Bối cảnh: app desktop Tauri (Rust) cá nhân, Windows 11, dùng Claude (Pro/Max subscription, API key dự phòng). 10–20 Project × 20–50 tài liệu; docx, pdf, xlsx, md/txt, ảnh; chủ yếu tiếng Việt.

> Quy ước: mỗi khẳng định có URL nguồn chính chủ. Phần đánh dấu **[Suy luận]** là nhận định của người nghiên cứu, không có nguồn trực tiếp.

---

## 1. docx/pdf/xlsx → markdown, giữ vị trí để trích dẫn

### 1.1 Sidecar (Python / binary ngoài)

| Công cụ | Định dạng vào | Giữ vị trí? | Phụ thuộc / Windows | Nguồn |
|---|---|---|---|---|
| **MarkItDown** (Microsoft, MIT) | PDF, Word, Excel, PowerPoint, ảnh (EXIF + caption), HTML, CSV/JSON/XML, ZIP, EPub | **PDF: không chèn số trang** — mỗi trang chỉ được `append(text.strip())`. **XLSX: có heading `## <tên sheet>`** nhưng render qua pandas `to_html(index=False)` → **mất số dòng / địa chỉ ô** | Python 3.10–3.14, `pip install 'markitdown[all]'`; PDF dùng pdfplumber + pdfminer | [README](https://github.com/microsoft/markitdown), [_pdf_converter.py](https://raw.githubusercontent.com/microsoft/markitdown/main/packages/markitdown/src/markitdown/converters/_pdf_converter.py), [_pdf.py](https://raw.githubusercontent.com/microsoft/markitdown/main/packages/markitdown/src/markitdown/converter_utils/_pdf.py), [_xlsx_converter.py](https://raw.githubusercontent.com/microsoft/markitdown/main/packages/markitdown/src/markitdown/converters/_xlsx_converter.py) |
| MarkItDown OCR | plugin `markitdown-ocr` "adds OCR support to PDF, DOCX, PPTX, and XLSX converters, extracting text from embedded images using **LLM Vision**" — tức là OCR qua LLM, không phải local; image captioning "rely on web-hosted services" | — | — | [README](https://github.com/microsoft/markitdown) |
| **Docling** (IBM / LF AI) | PDF, DOCX, XLSX, PPTX, ảnh (PNG, JPEG, TIFF, BMP, WEBP), HTML, … | **Có**: DoclingDocument lưu "Layout information (i.e. bounding boxes) for all items" và "Provenance information"; xuất Markdown, JSON lossless, chunks JSONL cho RAG | Phụ thuộc **PyTorch** (nặng); OCR engine: EasyOCR, Tesseract (tesserocr hoặc CLI), RapidOCR (onnxruntime), OnnxTR…; Windows: tesserocr ≥2.12 có wheel prebuilt, cần `TESSDATA_PREFIX` | [Supported formats](https://docling-project.github.io/docling/usage/supported_formats/), [DoclingDocument](https://docling-project.github.io/docling/concepts/docling_document/), [Installation](https://docling-project.github.io/docling/getting_started/installation/), [Home](https://docling-project.github.io/docling/) |
| **Pandoc** | docx, xlsx, pptx, odt… **không đọc PDF** ("pdf" chỉ là output) | docx giữ heading tốt; **[Suy luận]** docx là flow-document nên không có số trang cố định để giữ | Một binary đơn, có bản Windows | [Pandoc manual](https://pandoc.org/MANUAL.html) |

### 1.2 Rust (nhúng trực tiếp vào Tauri)

| Crate | Làm gì | Vị trí trích dẫn | Ghi chú | Nguồn |
|---|---|---|---|---|
| **calamine** | "pure Rust library to read Excel and OpenDocument Spreadsheet files" (xlsx/xlsm/xls/xlsb/ods) | **Tốt nhất**: `sheet_names()`, `worksheet_range()`, `Cell` = "a cell position and value", `used_cells()` → giữ được sheet + toạ độ ô (tự sinh A1) | Thuần Rust, không phụ thuộc ngoài | [docs.rs/calamine](https://docs.rs/calamine/latest/calamine/) |
| **pdf-extract** | Text PDF | `extract_text_by_pages` → `Vec<String>` mỗi trang một phần tử → **giữ được số trang** | Thuần Rust; chất lượng layout/bảng hạn chế **[Suy luận]** | [docs.rs/pdf_extract](https://docs.rs/pdf-extract/latest/pdf_extract/) |
| **pdfium-render** | Text + render trang thành ảnh (để OCR / gửi Claude vision) | Theo trang | Cần thư viện Pdfium (dynamic, hoặc feature `static`); binary prebuilt Windows x64/arm64/x86 từ pdfium-binaries | [docs.rs/pdfium-render](https://docs.rs/pdfium-render/latest/pdfium_render/), [pdfium-binaries](https://github.com/bblanchon/pdfium-binaries) |
| **Kreuzberg / xberg** | Rust core, "107 formats"; OCR backend Tesseract (native FFI, có Windows), PaddleOCR… | Có metadata, phân loại trang; README không mô tả rõ page-number tracking | MIT; `cargo add xberg` | [GitHub](https://github.com/kreuzberg-dev/kreuzberg) |
| **Extractous** | Rust core + Apache Tika biên dịch GraalVM thành shared lib | — | OCR cần Tesseract cài riêng; README chỉ ví dụ Debian, không nói Windows | [GitHub](https://github.com/yobix-ai/extractous) |
| docx | **[Suy luận]** docx là ZIP + XML (`word/document.xml`); tự parse heading (`w:pStyle` Heading1..n) bằng `zip` + `quick-xml` là đủ cho việc giữ vị trí theo heading; hoặc gọi pandoc | heading | — | — |

### 1.3 Đánh đổi (tóm tắt)
- **Độ chính xác bảng/layout PDF**: Docling > (pdfplumber/MarkItDown ≈ pdfium text) > pdf-extract **[Suy luận, dựa trên tính năng công bố: Docling có "page layout, reading order, table structure"]** ([Docling](https://docling-project.github.io/docling/)).
- **Vị trí trích dẫn**: MarkItDown **mất số trang PDF và địa chỉ ô xlsx** (xem code ở trên) → phải tự chèn marker nếu dùng. Rust per-page (pdf-extract/pdfium) + calamine giữ được trực tiếp.
- **Bundle/Windows**: Docling kéo PyTorch + Python runtime (hàng trăm MB–GB **[Suy luận]**); MarkItDown nhẹ hơn nhưng vẫn cần Python; Pandoc 1 binary; Rust crates biên dịch vào app (pdfium thêm 1 DLL).

---

## 2. Ảnh & PDF scan: OCR local hay Claude vision?

**Claude vision / PDF support (nguồn Anthropic):**
- PDF: Claude nhận cả text trích xuất **và ảnh từng trang**; text "typically uses 1,500–3,000 tokens" mỗi trang, ảnh trang "at most 1,568 visual tokens"; tối đa 600 trang/request (100 nếu context < 1M) và 128 MB. ([PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support))
- **.docx/.xlsx không được hỗ trợ trong document block** — "convert them to text or PDF first". ([PDF support](https://platform.claude.com/docs/en/build-with-claude/pdf-support))
- Ảnh: JPEG/PNG/GIF/WebP, tối đa 8000×8000 px, 20 ảnh/tin nhắn trên claude.ai, 100–600 ảnh/request API; hạn chế: "might hallucinate or make mistakes when interpreting low-quality, rotated, or very small images"; nén JPEG mạnh "can make text difficult to read". ([Vision](https://platform.claude.com/docs/en/build-with-claude/vision))
- **Citations API**: PDF → trích dẫn theo **số trang (1-indexed)**; plain text → **char index**; custom content → **block index** (dùng block = đoạn/heading/ô để trích dẫn chính xác). "Claude can cite text but not images" — tức **trang scan không có text layer sẽ không được trích dẫn qua Citations**. ([Citations](https://platform.claude.com/docs/en/build-with-claude/citations))
- Claude Code `Read`: đọc ảnh trực tiếp; PDF >10 trang đọc theo range ≤20 trang, cần `pdftoppm` (poppler) trên Windows; **từ chối .xlsx**. ([Tools reference](https://code.claude.com/docs/en/tools-reference))

**OCR local:**
- Tesseract có model tiếng Việt: `vie.traineddata` (~12.4 MB) và `script/Vietnamese.traineddata` trong tessdata_best ([API listing](https://api.github.com/repos/tesseract-ocr/tessdata_best/contents/), [script/](https://api.github.com/repos/tesseract-ocr/tessdata_best/contents/script)).
- Bộ cài Windows UB Mannheim, bản 5.5.3 (2026-07-24) ([wiki](https://github.com/UB-Mannheim/tesseract/wiki)); Docling hỗ trợ cài qua winget `UB-Mannheim.TesseractOCR` ([Docling install](https://docling-project.github.io/docling/getting_started/installation/)).
- Kreuzberg gọi Tesseract qua native FFI trên Windows ([GitHub](https://github.com/kreuzberg-dev/kreuzberg)).

**Đánh đổi [Suy luận]:** Nếu chỉ để Claude vision đọc lúc hỏi thì ảnh/scan **không thể grep/index** → agent không tìm thấy chúng trừ khi đã biết file. Mỗi lần hỏi lại tốn ~1.5k token/trang (+ quota subscription). Phương án cân bằng: **OCR một lần lúc ingest** (Tesseract vie, hoặc dùng Claude vision *một lần* để chép lời sang markdown khi chất lượng Tesseract kém — ví dụ chữ tay, bảng phức tạp), lưu markdown có marker trang; lúc trả lời, nếu cần kiểm chứng thì gửi ảnh trang gốc cho Claude.

---

## 3. Tìm kiếm: grep agentic có đủ không?

### 3.1 Bằng chứng từ Anthropic
- Claude Code dùng "primitives like glob and grep … retrieve files just-in-time", tránh "stale indexing"; đánh đổi: "slower than retrieving pre-computed data", và agent có thể "waste context by misusing tools". Gợi ý hybrid cho miền "less dynamic content" như legal/finance. ([Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents))
- Grep của Claude Code dựa trên **ripgrep**. ([Tools reference](https://code.claude.com/docs/en/tools-reference))
- Contextual Retrieval: knowledge base **< 200.000 token** thì có thể bỏ RAG, nhét cả vào prompt + prompt caching. Benchmark (failure = 1 − recall@20, baseline 5.7%): Contextual Embeddings → 3.7%; + Contextual BM25 → 2.9%; + reranking → 1.9%. Kết luận: **Embeddings + BM25 tốt hơn embeddings đơn thuần**. ([Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval))
- **Không tìm thấy benchmark chính chủ** so sánh "agentic grep" vs BM25/embedding trên corpus tiếng Việt.

### 3.2 Ước lượng quy mô **[Suy luận]**
50 tài liệu × ~10 trang × ~2.000 token ≈ **~1M token/Project**; toàn bộ ~10–20M token. → Vượt ngưỡng 200k, không nhét cả Project vào prompt được; nhưng corpus markdown chỉ vài chục MB → ripgrep quét toàn bộ trong mili-giây. Vấn đề của grep không phải tốc độ mà là **recall**: grep cần đúng chuỗi.

### 3.3 Vấn đề đặc thù tiếng Việt
- **Có dấu / không dấu**: grep thuần không khớp "hop dong" với "hợp đồng". Tantivy `AsciiFoldingFilter` đã map đầy đủ: `đ`/`Đ`→d/D, `ơ`, `ư`/`Ư`, `ạ`, `ế`, `ỗ`, `ự`, `ỳ`… ([tokenizer docs](https://docs.rs/tantivy/latest/tantivy/tokenizer/index.html), [ascii_folding_filter.rs](https://github.com/quickwit-oss/tantivy/blob/main/src/tokenizer/ascii_folding_filter.rs) — dòng 1007, 1043, 1065, 1168 cho Ư/ư/ự/ỳ). Analyzer gợi ý: `SimpleTokenizer → LowerCaser → AsciiFoldingFilter`, đăng ký qua `TokenizerManager`; có thể index 2 field (giữ dấu + bỏ dấu) để xếp hạng kết quả đúng dấu cao hơn.
- SQLite FTS5 (thay thế nhẹ): `unicode61 remove_diacritics 2` mới bỏ dấu đúng cho ký tự nhiều dấu như U+1ED9 "ộ" (giá trị mặc định 1 **không** bỏ) — rất quan trọng với tiếng Việt; có tokenizer `trigram` cho substring. ([FTS5](https://www.sqlite.org/fts5.html)) **[Chưa kiểm chứng]** liệu unicode61 có fold `đ`→d (đ không phải ký tự tổ hợp dấu) — cần test.
- **Tách từ**: tiếng Việt viết cách theo âm tiết nên tokenizer theo khoảng trắng cho token = âm tiết; dùng phrase query ("hợp đồng") để khớp từ ghép **[Suy luận]**.
- **Chuẩn hoá Unicode**: văn bản tiếng Việt có thể ở dạng dựng sẵn (NFC) hoặc tổ hợp (NFD) ([UAX #15](https://unicode.org/reports/tr15/)); nên chuẩn hoá NFC lúc ingest và lúc query, nếu không cả grep lẫn index đều trượt **[Suy luận]**.

### 3.4 Embedding local đa ngôn ngữ
- `fastembed-rs` (Rust, ONNX qua `ort`, có feature `directml` cho GPU Windows) hỗ trợ multilingual-e5-small/base/large, **BAAI/bge-m3**, paraphrase-multilingual-MiniLM/mpnet, reranker **bge-reranker-v2-m3**, jina-reranker-v2-base-multilingual. ([fastembed-rs](https://github.com/Anush008/fastembed-rs))
- bge-m3: "more than 100 working languages", input tới 8192 token, dense + sparse + multi-vector, vector 1024 chiều. ([HF bge-m3](https://huggingface.co/BAAI/bge-m3))
- Benchmark tiếng Việt: **VN-MTEB** (41 dataset, 6 task, 18 model) — model lớn dùng RoPE tốt hơn model dùng absolute positional embedding. ([arXiv 2507.21500](https://arxiv.org/abs/2507.21500)) Trang abstract không nêu tên model đứng đầu; cần đọc bản đầy đủ trước khi chọn model.

### 3.5 Kết luận cho câu hỏi tìm kiếm **[Suy luận dựa trên nguồn ở trên]**
- Grep-only **đủ dùng cho MVP** nếu agent biết thử nhiều biến thể (có dấu/không dấu, từ đồng nghĩa) và có danh mục tài liệu (tên, tóm tắt, heading) để định hướng — đúng mô hình hybrid của Claude Code (CLAUDE.md up-front + grep just-in-time).
- Nhưng tiếng Việt có dấu làm grep dễ trượt; **tantivy (BM25 + ASCII folding)** là bước tiếp theo rẻ, thuần Rust, cải thiện recall rõ nhất và trả về điểm số. Anthropic đo được BM25 + embeddings > embeddings; chưa có số liệu cho grep.
- Embedding local (bge-m3 qua fastembed-rs) chỉ cần khi người dùng hỏi theo ý nghĩa mà không trùng từ khoá; thêm vài trăm MB model **[Suy luận]** — để sau.

---

## 4. Lưu ý về subscription
Agent SDK: "Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits for their products … Use the API key authentication". ([Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)) App cá nhân dùng chính subscription của mình là vùng cần tự kiểm tra lại điều khoản; Citations/PDF document block là tính năng **Messages API** (API key). Nếu đi qua Claude Code/subscription thì trích dẫn phải tự làm bằng marker trong markdown + prompt yêu cầu trích `[file#trang/heading/ô]`.

---

## Khuyến nghị
1. **Ingest thuần Rust trước, sidecar tuỳ chọn**: xlsx → `calamine` (heading theo sheet, mỗi dòng kèm địa chỉ ô); PDF có text → `pdfium-render` (hoặc `pdf-extract`) theo trang, chèn marker `<!-- page N -->`; docx → parse XML hoặc pandoc giữ heading; md/txt giữ nguyên. Lưu thêm sidecar JSON ánh xạ đoạn → (file, trang/heading/sheet!ô). Chỉ thêm Docling (sidecar Python) nếu PDF bảng biểu phức tạp cho kết quả kém. **Không dùng MarkItDown làm nguồn trích dẫn** vì mất số trang và địa chỉ ô.
2. **OCR lúc ingest, không lúc hỏi**: Tesseract `vie` (UB Mannheim trên Windows) cho ảnh/scan; tài liệu khó thì cho Claude vision chép sang markdown *một lần* rồi cache. Luôn giữ ảnh trang gốc để Claude kiểm chứng khi cần.
3. **Chuẩn hoá NFC** mọi văn bản lúc ingest và query.
4. **Tìm kiếm theo tầng**: (a) MVP: agent grep/đọc markdown + manifest tài liệu mỗi Project; (b) thêm **tantivy** với analyzer `Simple → LowerCaser → AsciiFolding` (2 field có dấu/không dấu) làm tool `search` cho agent — đây là nâng cấp đáng làm sớm vì tiếng Việt; (c) embedding `bge-m3` + reranker qua `fastembed-rs` chỉ khi đo thấy thiếu recall ngữ nghĩa.
5. **Tự đo**: lập bộ ~30–50 câu hỏi tiếng Việt có đáp án (file + trang) trên dữ liệu thật, so recall@k của grep vs tantivy vs hybrid — không có benchmark công khai cho đúng tình huống này.
