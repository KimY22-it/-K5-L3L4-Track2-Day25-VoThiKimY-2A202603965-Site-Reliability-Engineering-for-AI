# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Võ Thị Kim Ý · MSSV:2A202603965 · Máy đo (CPU, số lõi, OS, Python): _(điền)_

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
SLI khả dụng dùng tỷ lệ request trả HTTP 200 trên tổng số request. 
SLI độ trễ dùng p95 TTFT của các request thành công. 
Lượt baseline đạt 137/137 request thành công (100%) và p95 TTFT là 203 ms, đạt hai ngưỡng 99% và 800 ms trong lượt đo này. 
Lý do tách TTFT/TPOT:
TTFT đo thời gian chờ token đầu tiên, còn TPOT đo thời gian sinh mỗi token tiếp theo. Tách hai chỉ số giúp nhận ra phản hồi bắt đầu chậm hay phần sinh nội dung kéo dài. Nguồn số đo là `results/baseline.json`.

**A2.** 
Lọc các dòng có `status = 200` và `ttft_ms` khác `null` từ `results/baseline.requests.jsonl`, thu được 137 mẫu. 
Sau khi sắp xếp tăng dần, lấy phần tử ở chỉ số `int(0,95 × 137) = 130` (đếm từ 0), theo cách tính của harness. Giá trị là **203 ms**, khớp với `ttft_ms.p95` trong `results/baseline.json`.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):
SLO khả dụng 99% cho phép 1% request lỗi. Cửa sổ 30 ngày có `30 × 24 × 60 = 43.200` phút, nên 1% tương đương **432 phút** nếu lưu lượng đều. Với tải đều 300 request/phút, ngân sách là `432 × 300 = 129.600` request lỗi trong 30 ngày.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do: _(điền)_

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule: _(điền)_

**E2.** Runbook cảnh báo page nhanh: _(điền)_

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang): _(điền)_

## Ghi chú dùng AI

_(điền)_
