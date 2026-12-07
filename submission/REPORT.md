# LAB 21 · Báo cáo (1 trang)

Nhóm: Cao Trung Hiếu (cá nhân, 2A202603993) · Máy: laptop NVIDIA RTX 3050 Ti 4 GB (Windows, bf16) · Adapter: live do tôi train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-CaoTrungHieu-2A202603993-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://huggingface.co/hieucaotrung/n21-lora · Công cụ AI đã dùng: Claude Code

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng. System prompt, câu user, các lượt trước và mọi `<tool_response>` là context. Tool result bị loại vì đó là lời của thế giới; train lên nó là dạy model tự bịa observation. Mode `everything` đẩy loss lên 100% token, chủ yếu là system prompt và tool result.

## 2 · Train
Config: r=16, α=32, dropout 0.05, all-linear, lr 2e-4, 1 epoch, effective batch 8 (batch 1 × grad accum 8), max_length 1536, seed 21, mask `last` · rows: 1040 (1058 trajectory → 782 PASS → 727 sau khử trùng → 1040 row tool-call; split theo `task_id`) · thời gian: 16.7 phút (130 step).
Batch 2 mặc định bị CUDA OOM trên GPU 4 GB nên hạ xuống batch 1; effective batch vẫn 8. Loss giảm từ 0.68 (step 5) xuống ~0.002–0.004, nhưng loss chỉ đo khả năng chép lại tool-call của dữ liệu train, không nói model có làm đúng task dev hay không, nên không dùng nó để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

20 dev task đầu tiên mỗi contract (`--limit 20`, do máy chậm), temperature 0.7, mọi run là `live`.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10432 |
| adapted | zero | 0.85 | 3284 |
| regression: contract còn lại (SQL) | base → adapted | 0.10 → 0.45 | |

(base zero: pass^k 0.15, 9494 tok/solved.)

Kết luận: trên contract A (tool-call), adapter zero-shot thắng prompt mạnh nhất của base (few-shot) rõ rệt: pass^3 0.35 → 0.85, và tốn ít token hơn ~3 lần cho mỗi task giải được vì prompt ngắn hơn và ít lượt hỏng hơn. Regression trên SQL (không train) không giảm mà tăng 0.10 → 0.45; tỉ lệ đúng định dạng SQL tăng 0.67 → 1.00, nên tôi đoán phần lớn mức tăng đến từ việc adapter bám định dạng/tắt thinking tốt hơn chứ không phải viết SQL giỏi hơn. Đây là giả thuyết, chưa kiểm chứng.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.85 |
| n21-f16.gguf | 1198.2 | 0.90 |
| n21-Q8_0.gguf | 639.4 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

Chat template có nằm trong GGUF (4168 ký tự, chạy bằng `llama-server --jinja`, llama.cpp b12977 bản Windows CPU), cùng 20 task ID với bước 3. f16 và Q8_0 không mất điểm (0.85 → 0.90, chênh 1 task, nằm trong nhiễu sampling); Q4_K_M giảm nhẹ 0.85 → 0.80 (1 task), chưa đủ để khẳng định là mất mát thật.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 20/60 dev task mỗi contract, k = 3, temperature 0.7, một seed train: chênh lệch 0.05 tương ứng 1 task, nên các khác biệt nhỏ (HF vs GGUF, Q8 vs Q4) là nhiễu; chỉ khoảng cách lớn 0.35 vs 0.85 là đáng tin.
- Mức tăng ở regression SQL chưa được giải thích chắc chắn (xem §3).
- HF chạy trên GPU (transformers), GGUF chạy trên CPU (llama.cpp): khác backend và cách sampling, nên so sánh export không hoàn toàn cùng điều kiện.
- Train và đánh giá trên Windows: phải tắt hub kernels (`USE_HUB_KERNELS=NO`, lỗi mạng) và bật `PYTHONUTF8=1` cho bước 4 (lỗi đọc file UTF-8); không đổi cách chấm.
