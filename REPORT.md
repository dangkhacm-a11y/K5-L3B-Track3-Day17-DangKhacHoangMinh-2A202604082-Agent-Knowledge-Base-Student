# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Dang Khac Hoang Minh · **MSSV:** 2A202604082 · **Provider / model:** `openai`, `gpt-4.1`, fast `gpt-4.1-mini`

## 0. Đọc repo

1. Benchmark dùng chung `llm.chat()` và cùng model generator; mỗi hệ thống chỉ khác context retrieval. `llm.imap()` chạy câu hỏi trên các worker riêng, rồi cộng usage về luồng gọi.
2. Mỗi trang có `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, `markdown`. Metadata điều khiển liên kết điều hướng, graph deterministic và mở rộng trang liên quan.
3. Bộ câu hỏi có `single_hop`, `multi_hop`, `cross_component`, `conflict`, `aggregation`, `unanswerable`. Flat có thể gặp khó ở câu nhiều bước, tổng hợp nhiều facts và mâu thuẫn giữa nguồn.

## 1. Khám phá corpus

| Section | Số trang |
|---|---:|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |

Corpus có 110 trang. Trang dài nhất `graph-nexus-timeline-js-api` (41.246 ký tự); ngắn nhất `examples-teammessages` (105 ký tự). So khớp 5-word shingles khác section tìm được 16 cặp gần trùng ở ngưỡng Jaccard 0,5. Symbol phổ biến nhất là `Chart.load` (12 trang), tiếp theo `Chart.layout` (10) và `Chart.foreground` (8).

Các trang Timeline JS/React có nhiều nội dung lặp, còn API và thông tin liên quan có thể nằm rải ở nhiều trang. Chunk độc lập có thể thiếu ngữ cảnh hoặc đưa nhiều bản gần trùng vào kết quả.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---:|---:|
| q01 | `graph-nexus-integrations-webgl` | Có | Có |
| q02 | `graph-nexus-integrations-webgl` | Có | Có |
| q03 | `graph-nexus-basics-layout-basics` | Có | Có |
| q04 | `graph-nexus-basics-combos`; `graph-nexus-basics-layout-basics` | Có | Có |
| q05 | `graph-nexus-features-self-links` | Có | Có |

Năm câu mẫu này chưa cho thấy khác biệt về việc có đưa gold page vào top-6 hay không. Breadcrumb giúp BM25 ghép từ chủ đề và heading ngay cả khi chunk bị tách khỏi phần còn lại của trang. Tokenizer tách `camelCase` và dotted API thành các thành phần để truy vấn khớp cả cách viết đầy đủ lẫn từng từ.

## 3. Agentic loop

Trace chi tiết từng câu và số token theo câu chưa được lưu trong artifact benchmark. Cần chạy và ghi trace cá nhân cho một câu dừng ở bước đầu, một câu dùng `follow_links`, và q24 hoặc q25 trước khi hoàn thiện phần này.

Trong benchmark, agentic đạt 94% accuracy, trung bình 2,1 LLM calls/câu và 0,0024 USD/câu; flat đạt 96%, 1 call/câu và 0,0025 USD/câu. Agentic dùng nhiều lượt gọi hơn nhưng chi phí trung bình gần flat trong lần chạy này.

## 4. Compiled wiki

Artifact `data/wiki/` hiện chỉ có 9 trang topic, và `out/index_costs.json` không có mục chi phí wiki. Có dấu hiệu wiki được build ở chế độ giới hạn/smoke test; vì vậy kết quả wiki 26% trong benchmark chưa đại diện cho index đầy đủ. Chạy `python -m kb.compile_wiki` toàn bộ corpus trước khi dùng kết quả wiki để kết luận.

Chưa có dòng `CONFLICT:` được lưu để trích và xác minh với trang nguồn. Sau khi build đầy đủ, kiểm tra `data/wiki/_lint.md` và đối chiếu mâu thuẫn PDF với `graph-nexus-features-pdf-export`, `graph-nexus-about-security` và `graph-nexus-integrations-third-party-libraries`.

## 5. Knowledge graph

Graph có 1.276 node và 4.859 cạnh; chi phí index là 110 calls, 119.430 input tokens, 81.336 output tokens, 479,1 giây và 0,8895 USD.

| Loại node / quan hệ | Số lượng | Lớp |
|---|---:|---|
| Page / Section / Symbol / Object | 110 / 11 / 266 / 11 | deterministic |
| MENTIONS / LINKS_TO / NEXT / IN_SECTION / MEMBER_OF | 434 / 347 / 95 / 110 / 415 | deterministic |
| MENTIONED_IN / RELATED | 1.448 / 850 | derived |
| CONFIGURED_BY / REQUIRES / PART_OF | 319 / 306 / 258 | LLM |
| DEFAULT_IS / ALTERNATIVE_TO / INCOMPATIBLE_WITH / REPLACED_BY / IGNORES | 117 / 76 / 44 / 21 / 19 | LLM |

Artifact không lưu tổng triple trước lọc hoặc lý do từng triple bị loại, nên chưa thể tính tỷ lệ loại theo ontology/evidence. Cần ghi thống kê này nếu muốn báo cáo chính xác. Cũng cần kiểm tra thủ công 3 triple hữu ích và một triple sai lọt qua bộ lọc.

## 6. GraphRAG

Theo benchmark q11 (mâu thuẫn PDF), graph đạt 0,5; flat và hybrid cũng đạt 0,5, còn wiki đạt 1,0. Wiki hiện chỉ là index giới hạn nên không dùng kết quả này để kết luận chất lượng wiki đầy đủ. GraphRAG đạt 88% accuracy và 86% gold-page recall; flat đạt 96% và 93%.

Danh sách trang trong subgraph q11 và thí nghiệm bỏ hub cut-off chưa được lưu. Cần chạy GraphRAG với q11 và so sánh graph mở rộng có/không có giới hạn hub để hoàn thiện nhận xét này.

## 7. Benchmark

Đã chạy 25 câu × 6 hệ thống (150 lượt), không còn lỗi trong kết quả mới nhất. Generator và judge dùng `gpt-4.1`; judge cost không tính vào bảng. Giá cấu hình là 2/8 USD mỗi triệu token strong và 0,4/1,6 USD mỗi triệu token fast.

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---:|---:|---:|---:|---:|---:|---:|
| closed_book | 32% | 0% | 2,05 | 1,0 | 52 / 70 | 0,0007 | 0 |
| flat | 96% | 93% | 1,24 | 1,0 | 1000 / 63 | 0,0025 | 0 |
| agentic | 94% | 92% | 2,59 | 2,1 | 1690 / 96 | 0,0024 | 0 |
| wiki | 26% | 0% | 0,98 | 1,0 | 1026 / 10 | 0,0021 | 0 |
| graph | 88% | 86% | 1,38 | 1,0 | 1920 / 60 | 0,0043 | 0 |
| hybrid | 90% | 93% | 1,24 | 1,0 | 2001 / 65 | 0,0045 | 0 |

Flat dẫn đầu tổng thể với 96%; agentic đạt 100% ở cross-component, multi-hop, single-hop và unanswerable, nhưng thấp hơn flat ở aggregation (50% so với 75%). Recall cao không đảm bảo đúng: q11 có recall 100% ở flat/graph/hybrid nhưng cả ba chỉ đạt 0,5, cho thấy khó tổng hợp mâu thuẫn. Wiki recall bằng 0 do recall tính theo slug trang nguồn còn hệ thống trả về trang wiki; index wiki hiện cũng bị giới hạn.

Chi phí graph index 0,8895 USD. So với flat, graph tốn thêm khoảng 0,0018 USD/câu nhưng accuracy thấp hơn 8 điểm phần trăm; hybrid tốn thêm khoảng 0,0020 USD/câu và accuracy thấp hơn 6 điểm. Chưa có điểm hòa vốn theo chất lượng trong kết quả hiện tại.

Kiểm tra tay 5 câu trả lời judge: **chưa thực hiện**. Cần chọn 5 câu, đọc answer/reference/reason trong `out/bench_results.jsonl` và ghi mức đồng ý. Giới hạn: chỉ 25 câu, một lần benchmark; chi phí phụ thuộc giá cấu hình trong `.env`; wiki index chưa đầy đủ.

## 8. Khuyến nghị

> Với bộ tài liệu SDK này, tôi sẽ chọn **flat RAG** làm baseline triển khai vì đạt 96% accuracy, 93% gold-page recall và chi phí thấp hơn graph/hybrid trong benchmark hiện tại. Agentic gần ngang về accuracy nhưng trung bình cần 2,1 lần gọi LLM. Tôi sẽ build lại wiki toàn corpus trước khi đánh giá nó, và cân nhắc graph/hybrid nếu truy vấn multi-hop là ưu tiên sản phẩm. Kết luận cần được xác nhận bằng bộ câu hỏi lớn hơn và kiểm tra tay judge.
