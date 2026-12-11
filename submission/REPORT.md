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
| starter (`results/before/chaos.json`) | 	76,81% / 167,8 ms / 1,0× | 0% / không có mẫu / 1,0× | 85,19% / 182,1 ms / 1,0× |
| `is_retryable` (`results/b-retryable/chaos.json`) | 76,81% / 165,7 ms / 1,0× | 0% / không có mẫu / 1,0× | 85,19% / 188,4 ms / 1,0× |
| `backoff_delay` (`results/b-backoff/chaos.json`) | 76,81% / 160,8 ms / 1,0× | 0% / không có mẫu / 1,0× | 85,19% / 258,2 ms / 1,0× |
| `CircuitBreaker` (`results/b-breaker/chaos.json`) | 76,81% / 165,4 ms / 1,0× | 0% / không có mẫu / 0,13× | 85,19% / 227,9 ms / 1,0× |
| `max_attempts` (`results/b-attempts/chaos.json`) | 91,30% / 190,6 ms / 1,188× | 0% / không có mẫu / 0,203× | 88,89% / 1.109,7 ms / 1,173× |
| `fallback_model` (`results/b-fallback/chaos.json`) | 100% / 197,2 ms / 1,290× | 100% / 127,7 ms / 1,203× | 87,65% / 1.122,1 ms / 1,309× |

**B2.** Status được retry và lý do:
Policy cho phép thử lại `429`, `503` và `504`. Với `429`, chờ ít nhất theo `Retry-After` nếu provider gửi header. `503` có thể là lỗi dịch vụ tạm thời, còn `504` cho biết lần gọi đã hết thời gian chờ. 
Giới hạn một lần retry trên mỗi model và dùng backoff có full jitter để giãn các lần gọi. `400` cần sửa request và `401` cần sửa thông tin xác thực. 
Gửi lại nguyên request trong hai trường hợp này thường lặp lỗi, tăng tải provider và kéo dài thời gian chờ. 
Trong lượt cuối, `fallback_share` của `outage` là 100%, cho thấy model dự phòng phục vụ toàn bộ lượt thành công khi model chính sập (`results/b-fallback/chaos.json`).

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
Trong `ratelimit`, khi chuyển từ lượt breaker sang lượt có một lần retry, `success_rate` tăng từ 85,19% lên 88,89%, nhưng p95 TTFT tăng từ 227,9 ms lên 1.109,7 ms và `good_rate` giảm từ 85,19% xuống 82,72% (`results/b-breaker/chaos.json`, `results/b-attempts/chaos.json`). 
Chờ `Retry-After` từ một giây trở lên đã vượt mục tiêu 800 ms của request phải đợi, trước cả thời gian xử lý lần gọi mới. Tôi chọn tôn trọng `Retry-After` và giới hạn một lần retry trên mỗi model để giữ cơ hội thành công khi provider hạn chế lưu lượng. 
Đánh đổi này vẫn làm giảm tỷ lệ request thành công đúng hạn. Ở lượt cuối có fallback, `ratelimit` đạt 87,65% success và 80,25% good rate, với p95 TTFT 1.122,1 ms (`results/b-fallback/chaos.json`).

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
`main-large` có 6 decode slot. Với mức công suất khoảng 15 request/s được mô tả trong lượt fairness, mỗi request giữ slot trung bình khoảng `6 / 15 ≈ 0,4` giây nếu các slot đều bận. 
Tôi đặt `tenant_rate_per_s = 8` để tenant có tải đều 5 request/s còn dư địa, trong khi một tenant gửi 30 request/s chỉ có thể duy trì khoảng 8 request/s sau khi hết burst. 
Hai luồng khi đó đưa vào khoảng `8 + 5 = 13` request/s, dưới ước lượng công suất. `tenant_burst = 10` cho phép hấp thụ dao động ngắn của tải, nhưng cũng có thể lấp cả 6 slot. 
Tôi chọn ngưỡng shedding 12 request đang xử lý để giới hạn số request có thể chờ thêm. Lượt chỉ có bucket cho `shop.good_rate = 100%` (`results/c-bucket/fairness.json`).

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
Ở mốc cuối phần B, `shop` có good rate 16,67% và p95 TTFT 10.014,4 ms. `noisy` có good rate 4,92% và p95 TTFT 10.892,8 ms (`results/c-before/fairness.json`). Với bucket và shedding, `shop` đạt 100% và 386,5 ms, còn `noisy` đạt 28,20% và 422,7 ms (`results/fairness.json`). So với lượt chỉ có bucket, p95 của `shop` giảm từ 638,1 xuống 386,5 ms, còn good rate của `noisy` giảm từ 29,18% xuống 28,20% (`results/c-bucket/fairness.json`). 
Log cuối ghi 216 request `noisy` bị bucket chặn và 3 request `noisy` nhận 503 sớm do `shed` (`results/fairness.requests.jsonl`). Từ chối sớm tránh đưa thêm request vào hàng đợi khi gateway đã có nhiều request đang xử lý, bảo vệ độ trễ của các request đã được nhận với chi phí là một số request bị từ chối.

**C3.** Token bucket khi có nhiều replica và bản production:
Với ba replica và một bucket trong bộ nhớ trên mỗi replica, một tenant trải tải qua cả ba có thể dùng tổng hạn mức refill và burst lên tới ba lần giá trị cấu hình cho một replica. 
Trong production, có thể dùng một bucket Redis chung cho mỗi tenant và dùng Lua để đọc trạng thái, refill, trừ token và cập nhật thời điểm trong một thao tác nguyên tử. 
Nên tính hạn mức theo chi phí token đầu vào và đầu ra, chẳng hạn giữ chỗ theo giới hạn đầu ra ở lúc nhận request rồi đối soát theo token sinh thực tế sau khi stream kết thúc.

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
