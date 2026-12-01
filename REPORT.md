# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Mai Tuấn Anh · **MSSV:** 2A202603574 · **Provider / model:** `LLM_PROVIDER=openai` (Gemini OpenAI-compatible), `MODEL_STRONG=gemini-3.5-flash-lite` (wiki compile dùng `gemini-3-flash-preview`), `MODEL_FAST=gemini-3.5-flash-lite`

## 0. Đọc repo (mục 0.1)

1. **Tính công bằng & cộng dồn token:** Mọi hệ thống đều gọi cùng hàm `llm.chat()` với cùng `MODEL_STRONG`, `ANSWER_SYSTEM` và `max_tokens` (chỉ khác `context` đầu vào). `kb/llm.py` dùng `threading.local()` (`_local.usage`) cho từng thread trong `imap()`/`pmap()`, rồi cộng dồn vào `Usage` của thread cha qua `_merge()` dưới `_lock`.
2. **Metadata của `data/raw/*.md`:** gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`. `prev/next` và `links` dùng cho `tool_follow_links` (Part 3) và cạnh `NEXT`, `LINKS_TO` (Part 5); `symbols` dùng để tạo node `Symbol`/`Object` và cạnh `MENTIONS`, `MEMBER_OF` (Part 5).
3. **Các loại câu hỏi trong `data/questions.json` (25 câu):** `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán ban đầu: `flat` sẽ yếu ở `multi_hop`, `cross_component`, `conflict` và `aggregation` vì chỉ lấy top-6 chunk một lần theo từ khoá.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | **Tổng** | **110** |

Trang ngắn nhất: `examples-teammessages` (105 chars) · dài nhất: `graph-nexus-timeline-js-api` (41,246 chars) · Số cặp gần trùng (Jaccard ≥ 0.5 khác section): **16** (`timeline-react-*` vs `timeline-js-*`) · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8).

**Nhận xét:** Corpus có 16 cặp gần trùng giữa `timeline-js` và `timeline-react` dễ chiếm hết top-k của BM25 nếu không lọc trùng. Ngoài ra, nhiều quy tắc ràng buộc nằm rải rác ở các trang khác nhau (ví dụ `3D view` và `map mode`) hoặc thậm chí mâu thuẫn trực tiếp giữa các trang (`pdf-export` vs `security`), khiến truy hồi chunk đơn lẻ dễ bỏ sót vế còn lại.

## 2. Chunking, BM25, flat RAG

`fixed` tạo 499 chunks (median 1200, max 1200 chars); `heading` tạo 808 chunks (median 386, max 3578 chars). Trên 23 câu có `gold_pages`, tỉ lệ đưa đủ mọi trang gold vào top-6: `fixed` **19/23**, `heading` **20/23**.

| Câu hỏi | Gold page(s) | `fixed` top-6 | `heading` top-6 |
|---|---|---:|---:|
| `q01` (WebGL support) | `graph-nexus-integrations-webgl` | Có | Có |
| `q09` (combos + map mode) | `basics-map-mode`, `basics-combos` | Thiếu | Thiếu |
| `q10` (3D view + map mode) | `features-3d-view`, `basics-map-mode` | Thiếu | Thiếu |
| `q11` (PDF export conflict) | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | **Thiếu** | **Có** |
| `q18` (deprecation + upgrading) | `about-deprecation-process`, `installing-upgrading` | Thiếu | Thiếu |

**Vai trò breadcrumb & tokenizer:** Breadcrumb (`Title > H2 > H3`) giữ lại ngữ cảnh phân cấp cho từng đoạn ngắn (ví dụ `PDF Export > Dependencies`), giúp BM25 khớp cả tên tính năng lẫn mục con thay vì bị trôi ngữ cảnh như `fixed`. Tokenizer tách `camelCase` và `dotted.names` (`GraphNexus.webGLSupport` → `graph`, `nexus`, `web`, `gl`, `support`) giúp câu hỏi ngôn ngữ tự nhiên vẫn khớp được tên API viết liền.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| `q01` (dừng bước 1) | 1 | `answer()` | Judge đánh giá đủ ngay sau `tool_search` ban đầu |
| `q02` (nhiều bước) | 4 | `search("GraphNexus mode canvas...")` → `search("canvas rendering...")` → `open_page("graph-nexus-integrations-webgl")` → `answer()` | Đủ ngữ cảnh sau khi đọc full page |
| `q24` (unanswerable) | 3 | `search(...)` × 3 | Hết hoặc không tìm thêm được chunk mới (`added=0`), `sufficient=False` |
| `q25` (unanswerable) | 2 | `search("Svelte installation")` → `search("Svelte")` | Bị kẹt (`added=0`), `sufficient=False` |

**Chi phí so với flat:** `agentic` gọi trung bình **2.4** LLM calls/câu (tốn thêm ~1.4 call `MODEL_FAST` + 1 call `MODEL_STRONG`), token vào tăng từ 1,057 → 2,262 (+114%), latency tăng từ 2.09s → 12.94s, đổi lại accuracy nhỉnh hơn từ 96% → 98%.

## 4. Compiled wiki

- **Dòng `CONFLICT:` trong `data/wiki/export.md` (và `_lint.md`):**
  > `CONFLICT: PDF export needs no external dependencies and is built into Nexus [graph-nexus-features-pdf-export] vs Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins [graph-nexus-about-security].`
- **Kiểm chứng trên trang gốc:**
  - `data/raw/graph-nexus-features-pdf-export.md` (mục `## Dependencies`): *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."*
  - `data/raw/graph-nexus-about-security.md`: *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."*
- **Chi phí index wiki (`out/index_costs.json`):** bước `compile` (22 topic, `gemini-3-flash-preview`): **22 calls**, **43,882** in / **20,547** out tokens, **$0.0645** (cộng thêm bước `enrich` 110 calls bằng `MODEL_FAST` từ cache trước đó). Tổng cộng phát hiện **19** dòng `CONFLICT:` trên 22 chủ đề.

## 5. Knowledge graph

Đồ thị đầy đủ có **665 nodes** và **2,489 edges** (`out/triples.jsonl` giữ lại **362** triple hợp lệ từ 110 trang):

| Lớp | Thành phần chính | Số lượng |
|---|---|---:|
| Deterministic | `Page` (110), `Symbol` (266), `Section` (11), `Object` (11) | 398 nodes |
| Deterministic | `MENTIONS` (434), `LINKS_TO` (347), `MEMBER_OF` (256), `IN_SECTION` (110), `NEXT` (95) | 1,242 edges |
| LLM | `Option` (74), `Feature` (65), `Value` (32), `Component` (26), `Method` (25), `Library` (24), `Mode` (12), `Event` (9) | 267 nodes |
| LLM | `CONFIGURED_BY` (106), `PART_OF` (103), `REQUIRES` (92), `DEFAULT_IS` (36), `INCOMPATIBLE_WITH` (8), `ALTERNATIVE_TO` (6), `IGNORES` (6), `REPLACED_BY` (5) | 362 edges |
| Derived | `MENTIONED_IN` (515), `RELATED` (370) | 885 edges |

- **3 triple hữu ích nhất:**
  1. `3D View -[INCOMPATIBLE_WITH]-> map mode [graph-nexus-features-3d-view]`
  2. `centrality metrics -[IGNORES]-> Self Links [graph-nexus-features-self-links]`
  3. `degrees -[IGNORES]-> Self Links [graph-nexus-features-self-links]`
- **1 triple sai lọt qua bộ lọc:** `Reveal Events -[INCOMPATIBLE_WITH]-> Reveal Events [graph-nexus-timeline-react-heatmap]` (evidence: *"Note that event folds are unavailable when using `reveal`."*). Lọt qua `evidence_ok` vì các từ `"reveal"` và `"event"` đều có mặt trong câu trích dẫn, dù quan hệ đúng phải là `reveal` xung đột với `event folds` chứ không phải tự xung đột với chính nó.

## 6. GraphRAG

- **`q11` (mâu thuẫn PDF):** Với `HUB_DEGREE=40`, subgraph mở rộng tới **175 nodes, 459 edges, 58 pages** (bao gồm cả 3 trang gold `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries`), nhưng bước `textualize` chỉ giữ top-6 trang theo số fact nên cuối cùng `graph` đạt recall 67% và điểm 0.5 (trong khi `flat` top-6 cũng chứa cả 3 trang gold nhưng chỉ đạt 0.5).
- **Nếu bỏ hub cut-off (`HUB_DEGREE=10000`):** subgraph phình lên **273 nodes, 719 edges, 93/110 pages** — gần như toàn bộ corpus bị kéo vào qua các trang hub như `graph-nexus-api` và `site`, làm loãng xếp hạng trang khi chọn `MAX_PAGES=6`.

## 7. Benchmark

Bảng chính từ `out/benchmark.md` (25 câu · `MODEL_STRONG=gemini-3.5-flash-lite` · giá `0.30 / 2.50` USD per 1M tokens):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 34% | 0% | 1.86 | 1.0 | 41 / 75 | 0.0002 | 0 |
| flat | 96% | 93% | 2.09 | 1.0 | 1057 / 64 | 0.0005 | 0 |
| agentic | 98% | 92% | 12.94 | 2.4 | 2262 / 107 | 0.0006 | 0 |
| wiki | 68% | 94% | 2.21 | 1.0 | 1576 / 44 | 0.0006 | 0 |
| graph | 80% | 78% | 3.03 | 1.0 | 2608 / 48 | 0.0009 | 0 |
| hybrid | 40% | 46% | 61.48 | 0.4 | 1207 / 20 | 0.0004 | 14 |

*(Ghi chú: `hybrid` gặp 14 lỗi `429 RateLimitError` do hết quota ngày ở cuối lượt chạy; trên 11 câu hoàn thành trước khi hết quota, `hybrid` đạt 10/11 = 91%.)*

1. **Hệ thống thắng theo loại câu:** `agentic` thắng `aggregation` (100% vs `flat` 75% ở `q07` nhờ tìm đủ cả `betweenness`, `PageRank`, `eigencentrality`); `wiki` thắng tuyệt đối `conflict` (100% ở `q11` nhờ có mục `## Conflicts and caveats` gom sẵn hai nguồn đối lập); `flat` và `agentic` đồng hạng 100% ở `single_hop`, `multi_hop`, `cross_component`, `unanswerable`.
2. **Recall vs Accuracy:** Recall cao chưa chắc đúng (`wiki` có recall 94% cao nhất nhưng accuracy chỉ 68% vì các bài wiki tóm tắt mất chi tiết nhỏ như tên arrangement ở `q04` hoặc `combos` ở `q09`). Ngược lại `graph` ở `q13` có recall 100% nhưng vẫn bị 0.0 do chunk được chọn không chứa đúng đoạn API bị thay thế.
3. **Điểm hoà vốn:** `flat` tốn **$0.0005/câu**; `wiki` tốn **$0.0006/câu** (chưa kể $0.0645 compile); `graph` tốn **$0.0009/câu** (chưa kể $0.1068 build). Vì chi phí mỗi câu của `wiki` và `graph` đều **cao hơn** `flat`, chúng **không bao giờ hoà vốn** về mặt tiền token trên corpus này.
4. **Kiểm tra tay 5 câu & thiên lệch judge:** Kiểm tra `flat/q11` (0.5), `wiki/q11` (1.0), `graph/q07` (0.0), `agentic/q07` (1.0), `closed_book/q03` (1.0) → đồng ý **5/5**. Khi judge dùng cùng model với generator, có thể xảy ra *self-preference bias* (ưu tiên văn phong của chính mình) và thiên vị câu trả lời dài/có cấu trúc.
5. **Bootstrap 95% CI (1,000 lần lấy mẫu lại 25 câu):** `agentic - flat`: `[0.000, +0.060]` (chứa 0, chưa đủ bằng chứng hơn `flat`); `graph - flat`: `[-0.300, -0.040]`; `wiki - flat`: `[-0.460, -0.100]`.
6. **Giới hạn:** Cỡ mẫu nhỏ (25 câu, nhóm `conflict` chỉ có 1 câu), chạy 1 lần, `hybrid` thiếu 14 câu do quota 429, và giá trong `.env` là giá tham chiếu ước lượng.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty (~100–500 trang), tôi sẽ chọn **flat RAG (heading chunking + BM25 có tách `camelCase`)** làm mặc định, kết hợp **agentic loop** cho các câu hỏi phức tạp nhiều vế vì `flat` đạt **96% accuracy** với chi phí chỉ **$0.0005/câu** và độ trễ **2.09s**, không tốn chi phí index LLM. Tôi chỉ bổ sung **compiled wiki** (hoặc lint định kỳ) nếu mục tiêu chính là phát hiện mâu thuẫn tài liệu (`q11`: `wiki` đạt 100% vs `flat` 50%)."*
