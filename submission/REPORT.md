# LAB 21 · Báo cáo (1 trang)

Nhóm: Hoàng Bảo Nguyên (2A202603384), bài cá nhân · Máy: laptop Windows 11, GPU NVIDIA RTX 5050 Laptop 8 GB (bf16), torch 2.11 cu128 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-HoangBaoNguyen-2A202603384-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/11ZyXAtIrUPEZ0weqc74ar0DjyTu8FckL (n21-lora-adapter.zip, n21-Q4_K_M.gguf, n21-Q8_0.gguf, n21-f16.gguf) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5): cài môi trường, chạy các bước, soạn nháp nhận xét và báo cáo; mọi số liệu lấy từ `results/`

## 1 · Mask audit
Trên row mẫu A-0002 (bước 3/4), chỉ 37/1194 token (3.1%) mang loss: khối `<tool_call>` của quyết định cuối và `<|im_end|>`. System prompt, câu người dùng, các lượt gọi tool trước và mọi `tool_response` bị loại: tool result là lời của database, train lên nó là dạy model tự bịa observation. Render cả trajectory thành một row thì chỉ 1/4 lượt có prompt inference là prefix của text train, nên pipeline tách mỗi quyết định thành một row (prefix khớp: True).

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear, lr 2e-4 (cosine, warmup 10), 1 epoch, batch 2 × accum 4 = 8, max_length 1536, seed 21 · 10.09M tham số train (1.67%) · rows: 1040 (pool 1058 → 782 PASS → 727 sau khử trùng → 1040 row tool-call; split theo `task_id`, `assert_no_leak` qua) · thời gian: 12.9 phút (130 step).
Loss giảm từ 0.68 (step 5) xuống ~0.003 (step 130), nhưng loss chỉ đo khả năng chép lại 34,400 token quyết định trong train; nó không nói model có gọi đúng tool trên task dev chưa từng thấy hay không, nên kết luận dựa vào pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev tool-call, cùng task IDs cho mọi run, temperature 0.7, nhãn `live` cho tất cả. Base được thử zero, few (4 ví dụ) và many (12 ví dụ).

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13081 |
| adapted | zero | 0.97 | 3465 |
| regression: contract còn lại | base → adapted | 0.10 → 0.43 | |

Các mode khác của base: zero 0.07 (16434 tok/solved), many 0.27 (28678 tok/solved). Few và many hoà nhau ở 0.27; `compare.json` chọn few (script lấy mode đầu tiên khi hoà), và few cũng rẻ hơn ~2.2 lần token nên là baseline hợp lý; so với many thì kết luận không đổi.

Kết luận: trên contract A (tool-call) adapter thắng rõ prompt mạnh nhất của base: pass^3 0.27 → 0.97 (58/60 task đúng cả 3 lượt), với prompt ngắn hơn (1055 so với 1917 token/call) và ít token hơn ~3.8 lần cho mỗi lượt giải được. Lỗi chính của base few là không đổi trạng thái xe, không huỷ lô, hoặc trả lời mà không gọi `get_shipment`. Trên contract B (SQL, không train) không thấy regression mà còn tăng 0.10 → 0.43; phần lớn do định dạng: base few sai format ở 51/180 lượt (format 0.72) còn adapted 1.00. Đây là quan sát, chưa phải kết luận chắc: có thể adapter học được thói quen trả lời gọn một khối rồi dừng, nhưng chúng tôi chưa kiểm tra riêng.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

So trên 30 task dev đầu, k = 3, cùng task IDs (`same_task_ids: true`). Export không làm mất điểm: bản HF trước export trượt 1/30 task (A-0075, 1/3 lượt đúng), cả ba file GGUF đúng 30/30; chênh một task nằm trong nhiễu lấy mẫu (llama-server dùng sampler và seed khác transformers). Chat template nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự) và được llama-server dùng qua `--jinja`. Ghi chú: cột tok/solved của dòng "trước export" trong `results/export.json` vẫn là số của 60 task.

**Bonus · `--no-template-kwargs`** (cùng 30 task, k = 3; kết quả ở `results/bonus-no-template-kwargs-*.json`):

| file | pass^k | pass^1 | format | tok/solved |
|---|---|---|---|---|
| n21-f16.gguf, có `enable_thinking=false` | 1.00 | 1.00 | 1.00 | 2986 |
| n21-f16.gguf, không gửi | 0.20 | 0.38 | 0.90 | 5278 |
| n21-Q4_K_M.gguf, không gửi | 0.23 | 0.31 | 0.90 | 7675 |

Bỏ `enable_thinking=false` thì template trong GGUF không chèn khối `<think></think>` rỗng vào generation prompt, nên model bắt đầu bằng chế độ suy nghĩ. Đây là prefix khác với lúc train (mọi row train đều kết thúc bằng khối think rỗng). Lỗi chủ yếu là "không có câu trả lời cuối" (43/90 lượt với f16, 49/90 với Q4_K_M): nhiều lượt tiêu hết 160/160 token ngay lượt đầu vào phần suy nghĩ mà chưa kịp gọi tool. Cùng file, cùng trọng số, chỉ khác một tham số của template mà pass^k giảm từ 1.00 xuống 0.20. Vì vậy file GGUF phải được đo lại cùng đúng cách gọi template của lúc train.

## 5 · Điều chúng tôi chưa chắc
- Chỉ một seed train và một cấu hình; 60 task dev × k = 3, nên mỗi task chênh lệch 1/60 ≈ 0.017 pass^k. Hai task adapted còn trượt (A-0075, A-0200) chưa được phân tích kỹ.
- Task dev sinh cùng generator và cùng 6 family với train, nên 0.97 đo khả năng trong phân phối, không phải tổng quát hoá sang yêu cầu kiểu mới.
- Checker là bản v3; điểm chỉ tốt bằng checker (xem lịch sử lỗ hổng trong `data/README.md`).
- Môi trường: Windows + GPU 8 GB. Để chạy được, chúng tôi tắt hub kernels (`USE_HUB_KERNELS=NO`, không có triton), giới hạn VRAM 85% và chạy many-shot ở batch 1 (các run khác batch 4) để tránh tràn VRAM; batch chỉ đổi thứ tự sampling, không đổi cách chấm. Các run base được chạy trước, adapted chạy sau trong một lần gọi `steps/3_compare.py` khác (base được tái dùng từ file JSON khi khớp model/contract/mode/k/task IDs). Export dùng llama.cpp b12977 bản Windows Vulkan, toàn bộ layer trên GPU.
- Regression SQL tăng chủ yếu nhờ format; chưa rõ adapter có thật sự viết SQL đúng hơn không (pass@1 bỏ qua lỗi format chưa được đo).
