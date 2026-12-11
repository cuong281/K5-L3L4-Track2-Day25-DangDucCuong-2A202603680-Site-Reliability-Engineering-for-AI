# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Đặng Đức Cường · MSSV: 2A202603680 · Máy đo (CPU, số lõi, OS, Python): AMD Ryzen 5 5600H (6 lõi / 12 luồng), Windows 11 Pro, Python 3.12.10

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`. Số "sau" lấy từ lần chạy `python lab.py all` cuối cùng với `submission/policy.py` và `submission/alerts.json` hiện tại (seed 25).

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:

- **SLI availability** = số request trả 200 / tổng số request, đếm theo request tại gateway (gần người dùng nhất, thấy cả lỗi do gateway tự sinh như `shed`, `breaker_open`). Tôi tính cả 429 `tenant_rate_limit` và 503 `shed` là lỗi: với người dùng cuối, request bị từ chối vẫn là request không được phục vụ. Hệ quả là admission control tiêu error budget, nên mọi giới hạn phải được chọn để chỉ chặn tải vượt capacity (xem C1).
- **SLI latency** = tỉ lệ request thành công có TTFT ≤ 800 ms (SLO: ≥ 95%). Trường `good_rate` của lab gộp cả hai điều kiện (thành công **và** TTFT ≤ 800 ms, `lab.py` hàm `summarize`), nên tôi dùng nó như chỉ số tổng hợp, nhưng vẫn báo `success_rate` và p95 TTFT riêng để biết request hỏng vì lỗi hay vì chậm.
- **Vì sao tách TTFT và TPOT.** (1) Người dùng cảm nhận khác nhau: TTFT là thời gian chờ chữ đầu tiên (hệ thống có phản hồi không), TPOT là tốc độ chữ chạy. (2) Nguyên nhân khác nhau, và số đo cho thấy rõ: ở baseline TTFT dao động 125 → 219 ms (p50 → p99) còn TPOT gần như hằng số 8,55 → 8,58 ms (`results/baseline.json`). Khi hàng đợi phình ở kịch bản fairness của bản starter, TTFT trung vị lên 5953 ms nhưng TPOT p50/p95 vẫn 8,58/8,58 ms (`results/before/fairness.requests.jsonl`). TTFT nhạy với hàng đợi, retry, backoff; TPOT chỉ phụ thuộc tốc độ decode của model. (3) Tổng thời gian là hai thành phần cộng lại: dòng log đầu của `results/baseline.requests.jsonl` có `ttft_ms` 172, `tpot_ms` 8,58, `output_tokens` 32, và 172 + 8,58 × 31 ≈ 438 = `total_ms`. Gộp thành một con số "latency" sẽ che mất việc nên sửa hàng đợi hay sửa model, và một câu trả lời dài với TTFT tốt có thể trông "chậm" hơn một câu ngắn với TTFT tệ.

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:

Đọc `results/baseline.requests.jsonl` từng dòng (`json.loads`), lọc `status == 200` được n = 137 (khớp `requests` × `success_rate` = 137 × 1,0). Sắp xếp tăng dần:

- **Cách của lab** (nearest-rank, `vlab/gateway.py` hàm `pct`: phần tử chỉ số `min(n−1, int(0,95·n))` = chỉ số 130): **188,0 ms**, khớp đúng `ttft_ms.p95` = 188,0 trong `results/baseline.json`.
- **Cách nội suy** (`statistics.quantiles(..., n=100)[94]`): 189,5 ms (`exclusive`, mặc định) và 187,2 ms (`inclusive`).

Chênh lệch đến từ định nghĩa percentile: nearest-rank trả về một mẫu có thật, còn nội suy lấy điểm giữa hai mẫu. Quanh vị trí 130 các giá trị là 172, 187, 187, **188**, 203, 203, 218: TTFT bị lượng tử hoá (nhiều giá trị trùng nhau, bước ~15 ms) nên nội suy rơi giữa 187–188 và 188–203. Với n = 137, đuôi 5% chỉ có 7 request (≥ 188 ms), nên p95 rất nhạy với một hai request chậm: báo percentile phải kèm số mẫu.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):

- Theo thời gian: 30 × 24 × 60 = 43 200 phút; × (1 − 0,99) = **432 phút ≈ 7,2 giờ**.
- Theo request: 300 req/phút × 43 200 phút = 12 960 000 request; × 1% = **129 600 request lỗi được phép**.

Hai cách chỉ tương đương khi lưu lượng đều. SLO của lab đếm theo request, mà lưu lượng mô phỏng ở Phần E là 300 req/phút ban ngày và 80 req/phút ban đêm (`lab.py`, hàm `synth_timeline`). Vì vậy cùng 1 giờ sự cố, ban ngày tiêu nhiều budget hơn: `fast_burn` (10:00, 60 phút, 25% lỗi) tiêu 4,66% budget, còn `slow_burn` (02:00–08:00, 360 phút, 8% lỗi) chỉ tiêu 2,40% dù dài gấp 6 lần (`results/alerts.json`, `budget_consumed`). Ước lượng "đều" cho `fast_burn` là 25 × 60 / 43 200 ≈ 3,5%, thấp hơn thực tế vì giờ cao điểm.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook (success / p95 TTFT ms / amplification). Các bước 1–4 đo bằng biến thể của chính `policy.py` (`python lab.py chaos --policy ... --out results/b1/<bước>`), **tắt phần C** (bucket và `max_inflight` = 1000, `should_shed` = False) để cô lập tác động của hook phần B; mỗi bước giữ mọi thay đổi trước đó.

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0,7681 / 172 / 1,0 | 0,0 / – / 1,0 | 0,8519 / 188 / 1,0 |
| 1. `is_retryable` {429, 502, 503} + `max_attempts` 3, chưa chờ (`results/b1/step1_retry/`) | 0,9855 / 157 / 1,275 | 0,0 / – / 3,0 | 0,8519 / 187 / 1,296 |
| 2. + `backoff_delay` full jitter, tôn trọng `retry-after` (`results/b1/step2_backoff/`) | 1,0 / 469 / 1,29 | 0,0 / – / 3,0 | 0,9136 / 1218 / 1,309 |
| 3. + `CircuitBreaker` (5 lỗi liên tiếp, reset 5 s) (`results/b1/step3_breaker/`) | 1,0 / 344 / 1,29 | 0,0 / – / 0,174 | 0,8765 / 1204 / 1,123 |
| 4. + `fallback_model` = `fallback-small` (`results/b1/step4_fallback/`) | 1,0 / 469 / 1,29 | 1,0 / 266 / 1,174 | 0,963 / 3141 / 1,543 |
| **bản cuối, có phần C** (`results/chaos.json`) | **1,0 / 437 / 1,29** | **1,0 / 328 / 1,174** | 0,9506 / 2234 / 1,506 |

- **Bước 1:** retry cứu `errors` từ 0,7681 lên 0,9855 (lỗi 20% độc lập, xác suất cả 3 lần lỗi = 0,2³ = 0,8%). Amplification 1,275 gần kỳ vọng 1 + 0,2 + 0,04 = 1,24. Nhưng với `outage` retry chỉ nhân tải: amplification 3,0 mà success vẫn 0, vì model đã chết thì thử lại bao nhiêu cũng vô ích.
- **Bước 2:** backoff đưa `errors` lên 1,0 nhưng p95 tăng 157 → 469 ms: mỗi retry cộng thêm thời gian chờ (trần 0,5 s) cộng thời gian của lần gọi mới. `ratelimit` được cứu một phần (0,8519 → 0,9136) nhờ chờ đúng `retry-after`, đổi lại p95 vượt 1 s.
- **Bước 3:** breaker mở sau 5 lỗi liên tiếp nên `outage` gần như không còn gọi vào model chết: amplification 3,0 → 0,174 (< 1 vì request bị breaker chặn không gọi provider), nhưng success vẫn 0 vì chưa có chỗ để chuyển. Ở `ratelimit` xuất hiện 7 × 503 `breaker_open` (`results/b1/step3_breaker/chaos-ratelimit.requests.jsonl`): gateway gọi `record(status == 200)` nên 429 cũng đếm là lỗi, chuỗi 429 làm breaker mở.
- **Bước 4:** fallback là thứ duy nhất cứu `outage` (0 → 1,0, `fallback_share` = 1,0: toàn bộ request được phục vụ bằng model nhỏ, chất lượng thấp hơn). Breaker + fallback giữ amplification 1,174, dưới trần 1,6.
- **Bản cuối** đạt cả ba ngưỡng: `errors` 1,0 ≥ 0,97, `outage` 1,0 ≥ 0,95, amplification 1,29 và 1,174 ≤ 1,6. Lưu ý p95 của `errors` dao động 344–469 ms giữa các lần chạy dù logic giống nhau (thời điểm thread), nên tôi không diễn giải các chênh lệch nhỏ đó như tác động của hook. Giới hạn đã biết: gateway chỉ hỏi `allow()` một lần trước vòng attempt, nên retry của request cũ có thể `record` lúc breaker đang half-open và bị tính như kết quả probe.

**B2.** Status được retry và lý do:

- **Retry 503, 502:** lỗi tạm thời phía provider (quá tải, stream rỗng); gửi lại y hệt có thể thành công. Chat completion ở đây không có tác dụng phụ nên gửi lại an toàn (idempotent); với API có side effect (trừ tiền, gửi email) phải có idempotency key.
- **Retry 429:** tạm thời và provider nói rõ bao lâu nữa thử lại; `backoff_delay` chờ đúng `retry-after` (+ jitter 0–0,1 s để các client không quay lại đồng loạt). Retry 429 mà không chờ thì gần như chắc chắn lại 429 (xem B3).
- **Không retry 504:** 504 là timeout/lỗi kết nối do gateway tự đặt; mỗi lần thử có thể tốn tới `request_timeout_s` = 10 s, retry 3 lần là 30 s, TTFT chắc chắn hỏng. Chuyển ngay sang fallback tốt hơn.
- **Không retry 4xx khác (400, 401, 403, 404):** lỗi do chính request (sai body, sai key, không có quyền, model không tồn tại); gửi lại y hệt chắc chắn lỗi y hệt. Retry 400/401 chỉ có hại: tăng amplification, tiêu ITPM của key, và vì `record` đếm mọi status khác 200 là lỗi, một client gửi request sai liên tục có thể làm **breaker mở oan**, chặn cả request hợp lệ của tenant khác.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:

Kịch bản: ITPM còn 15k/key, provider trả 429 với `retry-after` làm tròn, tối thiểu 1 s (`vlab/provider.py`). Đối chứng sạch là biến thể chỉ khác đúng một dòng `HONOR_RETRY_AFTER = False` (cùng `policy.py`, cùng seed):

| ratelimit (81 request) | Tôn trọng `retry-after` (`results/chaos.json`) | Không tôn trọng (`results/b1/no_retry_after_rate10/chaos.json`) |
|---|---|---|
| success / good | **0,9506** / **0,8148** | 0,7654 / 0,7654 |
| p95 TTFT | 2234 ms | **328 ms** |
| amplification | 1,506 | **1,111** |
| lỗi theo `reason` | 3 × `provider_429`, 1 × `breaker_open` | 15 × 503 `breaker_open`, 2 × `provider_429`, 2 × 429 `breaker_open` |

Cơ chế: (1) Không chờ thì retry rơi vào lúc bucket ITPM chưa nạp lại, lại nhận 429; chuỗi lỗi liên tiếp làm breaker của `main-large` mở. ITPM tính **theo key** (`p.bucket(api_key)` trong `vlab/provider.py`), nên fallback cùng key cũng bị 429 và breaker của nó cũng mở → 15 request 503. (2) Chờ `retry-after` cứu thêm ~15 request (success 0,77 → 0,95), nhưng request phải chờ có TTFT ≥ 1 s: p95 tăng gần 7 lần. Một phần request chờ xong vẫn kịp dưới 800 ms nên `good_rate` vẫn cao hơn (0,8148 so với 0,7654).

**Lựa chọn của tôi: tôn trọng `retry-after`.** Cả hai cách đều vi phạm SLO 99% ở kịch bản này, nhưng tôn trọng `retry-after` cho cả success lẫn good cao hơn; cái giá là đuôi TTFT dài và amplification cao hơn (1,506, vẫn dưới 1,6). Ngoài ra, phớt lờ `retry-after` ở đời thật có thể khiến provider phạt hoặc khoá key. Cách đúng lâu dài không nằm ở retry: giảm input token của prompt, xin tăng ITPM, hoặc dùng key riêng cho fallback.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:

- **Capacity:** 6 slot của `main-large`; thời gian phục vụ đo ở baseline W ≈ 393,6 ms (`total_ms` trung bình, `results/baseline.requests.jsonl`) ⇒ 6 / 0,394 ≈ 15,2 req/s; ramp đo được `max_goodput_rps` = 17,33 (`results/ramp_meta.json`). Tôi lấy capacity ≈ 15–17 req/s.
- **Cận dưới (không chặn tenant hợp lệ):** baseline và chaos gửi một tenant 8 req/s. Với rate 7, baseline mất 26/137 request vì 429 `tenant_rate_limit`, success 0,8102, `meets_slo` = False (`results/c1_rate7/baseline.json`) ⇒ rate phải > 8.
- **Cận trên (vẫn cô lập `noisy`):** ở fairness `shop` gửi 5 req/s; `noisy` bị chặn đúng bằng rate. Tổng `rate + 5` phải dưới capacity ≈ 15–17 để `shop` không xếp hàng ⇒ rate ≲ 10–12.
- **Thử 10 / 11 / 12** (`results/rate10|11|12/`): đều qua mọi ngưỡng, `shop.good_rate` đều 0,9444, nhưng p95 TTFT của `shop` tăng 360 → 468 → 594 ms vì `noisy` được vào nhiều hơn và chiếm slot. **Chọn 10**: thấp nhất trên cận dưới, giữ biên lớn nhất tới SLO 800 ms. Rate 7 cho `shop` good cao hơn (0,9722) nhưng cái giá là chặn nhầm tenant hợp lệ.
- **`tenant_burst` = 12:** cho phép một tenant dồn khoảng 1,2 giây lưu lượng ở rate 10 (đủ hấp thụ dao động Poisson của tenant 8 req/s) nhưng vẫn nhỏ hơn ~2 lần số slot, nên `noisy` không thể lấp đầy hàng đợi ngay khi bắt đầu spam. Bucket khởi tạo đầy để tenant mới không bị 429 oan. Tôi chưa đo riêng ảnh hưởng của burst; đây là lựa chọn bằng lập luận.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:

| fairness (341 request) | starter (`results/before/fairness.json`) | bản cuối (`results/fairness.json`) |
|---|---|---|
| `shop` success / good | 1,0 / **0,1111** | 0,9444 / **0,9444** |
| `shop` TTFT p50 / p95 | 6953 / 9937 ms | 141 / 375 ms |
| `noisy` success / good | 0,882 / 0,0557 | 0,3541 / 0,3541 |
| `noisy` lỗi | 28 × `provider_429`, 8 × `provider_504` | 194 × `tenant_rate_limit`, 3 × `shed` |
| toàn hệ thống good | 0,0616 | 0,4164 |

Ở bản starter không có gì bị từ chối: `shop` "thành công" 100% nhưng TTFT trung vị gần 7 s vì phải xếp hàng sau `noisy` ở 6 slot chung, nên chỉ 11% request đạt SLO; `noisy` còn bị timeout 10 s (504). Bản cuối từ chối 194 + 5 request **ngay lập tức** (`total_ms` ≈ 0, không tốn slot provider). Kết quả nghịch lý nhưng đúng cơ chế: `noisy` bị từ chối nhiều hơn mà số request tốt của nó **tăng** từ ≈ 17 lên ≈ 108 (0,0557 → 0,3541 × 305), và toàn hệ thống từ ≈ 21 lên ≈ 142 request tốt. Theo Little `L = λ·W`: khi λ vượt capacity, hàng đợi (L) phình và W của **mọi** request tăng, nên request xếp hàng vừa không kịp SLO vừa làm trễ request sau. Giới hạn λ ở cổng giữ hàng đợi ngắn, W nhỏ, nên request được nhận đều đạt SLO; client nhận 429/503 ngay có thể thử lại sau thay vì chờ 10 s rồi timeout. Rủi ro còn lại: `shop` vẫn mất 2/36 request vì `should_shed` là giới hạn toàn cục, không phân biệt tenant; biên tới ngưỡng 0,90 chỉ khoảng 2 request.

**C3.** Token bucket khi có nhiều replica và bản production:

- **3 replica, mỗi replica một bucket trong RAM:** mỗi tenant thực tế được tới 3 × rate (30 req/s thay vì 10), vượt capacity một provider; và nếu load balancer không chia đều, giới hạn còn thay đổi theo cách phân phối. Bucket theo replica không còn bảo vệ được tenant khác.
- **Cần trạng thái dùng chung:** Redis, một key mỗi tenant chứa `tokens` và mốc thời gian.
- **Phải nguyên tử:** đọc → tính nạp → trừ → ghi là bốn bước; hai replica xen kẽ sẽ cùng lấy một token (đúng race mà `TokenBucket.allow()` tránh bằng `threading.Lock`). Một Lua script chạy nguyên tử trên Redis giải quyết việc này; nên dùng đồng hồ của Redis (`TIME`) thay vì đồng hồ từng replica để tránh lệch giờ.
- **Giới hạn theo token, không theo request:** request LLM có chi phí rất khác nhau (`input_tokens`, `output_tokens` trong log), và provider giới hạn ITPM theo token của key (`vlab/provider.py`, chính là nguyên nhân 429 ở B3). Bucket theo request không ngăn được một tenant gửi prompt dài làm cạn ITPM của key chung. Bản production trừ input token khi nhận request, trừ ước lượng output token rồi điều chỉnh khi stream xong.
- **Khi Redis chết:** phải chọn fail-open (cho qua, giữ availability, mất cô lập) hoặc fail-closed (chặn, an toàn cho provider). Tôi chọn fail-open kèm giới hạn cục bộ thô ở từng replica (rate / số replica) làm lưới an toàn.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered (`results/before/ramp.csv`, `results/ramp.csv`):

| offered (req/s) | starter: goodput / p95 / good | bản cuối: goodput / p95 / good |
|---|---|---|
| 4 | 3,5 / 156 / 1,0 | 3,5 / 172 / 1,0 |
| 8 | 6,33 / 203 / 1,0 | 6,33 / 188 / 1,0 |
| 12 | 11,83 / 390 / 1,0 | 11,83 / 375 / 1,0 |
| 16 | **16,83** / 797 / 0,9619 | 17,0 / 547 / 0,9714 |
| 20 | 7,17 / 1594 / 0,3707 | 16,83 / 656 / 0,8707 |
| 24 | 6,83 / 3125 / 0,2828 | **17,33** / 656 / 0,7172 |
| 28 | 3,17 / 5187 / 0,1073 | **17,33** / 688 / 0,5876 |

Đầu gối (`first_step_below_slo_rps`) là **16 req/s ở cả hai** bản (`results/before/ramp_meta.json`, `results/ramp_meta.json`): nó do capacity của provider quyết định, không phải policy (ở bậc 16 mỗi tenant chỉ nhận ~5,3 req/s, dưới rate 10 của bucket). Khác biệt nằm ở **hình dạng sau đầu gối**. Starter: goodput sụp từ 16,83 xuống 3,17 (19% đỉnh) dù `success_rate` luôn 1,0, tức request không lỗi mà **trễ**: hàng đợi phình, p95 lên 5187 ms. Bản cuối: goodput **phẳng** ở ~17 req/s, ở 28 req/s bằng 100% `max_goodput_rps` (ngưỡng ≥ 80%), p95 giữ dưới 700 ms; `success_rate` = `good_rate` ở mọi bậc, tức request thừa bị từ chối nhanh còn request được nhận đều đạt SLO. Tải open-loop (Poisson, không chờ phản hồi) là điều kiện để thấy sự sụp này: tải closed-loop tự giảm tốc khi server chậm (coordinated omission) và sẽ che mất nó.

**D2.** Kiểm Little's law:

`main-large` có S = 6 slot (`vlab/provider.py`). Thời gian phục vụ ở tải thấp W ≈ 393,6 ms (`total_ms` trung bình, 137 request, `results/baseline.requests.jsonl`; khớp cơ chế: TTFT ~134,5 ms + 31 × 8,55 ms TPOT ≈ 400 ms). Thông lượng tối đa lý thuyết λ_max = S / W = 6 / 0,3936 ≈ **15,2 req/s**. Đo được `max_goodput_rps` = 16,83 (starter) và 17,33 (bản cuối), cao hơn ~10–14%. Lý do: (1) `goodput_rps` = request tốt / 6 s, nhưng các request đến cuối bậc vẫn được phục vụ sau khi 6 s kết thúc (tối đa ~0,5–0,7 s xả hàng), nên mẫu số thực tế lớn hơn 6 s; với ~6,7 s thì 104 / 6,7 ≈ 15,5 req/s, khớp 15,2. (2) W có thành phần ngẫu nhiên (TTFT nhân `0.7 + 0.6·rand`) và một phần `total_ms` là overhead gateway không chiếm slot. Kiểm thêm `max_inflight` = 14 bằng Little: ở λ ≈ 15–17 req/s, L = 14 ⇒ W tối đa ≈ 14 / 16 ≈ 0,9 s tính cả phục vụ, tức thời gian chờ thêm ≤ ~0,5 s; TTFT ≈ 135 ms + ≤ 500 ms vẫn dưới 800 ms, khớp p95 656–688 ms đo được ở các bậc 20–28.

**D3.** Số replica cho 60 req/s và giả định:

- Capacity một provider replica (6 slot): lấy 15 req/s (thận trọng, theo Little 15,2; số đo 17,33 bị phóng đại bởi cách tính goodput ở D2).
- Không chạy sát 100%: mục tiêu sử dụng 70% để chịu spike Poisson và giữ TTFT xa đầu gối (ở bậc 16 req/s đã có 3% request trễ SLO) ⇒ 15 × 0,7 = 10,5 req/s/replica.
- 60 / 10,5 ≈ 5,7 → **6 replica**, cộng 1 dự phòng (N+1) để mất một replica vẫn đủ: **7 provider replica** (42 slot `main-large`).
- Gateway: không phải nút thắt ở lab này (stdlib, chủ yếu chờ I/O); **2–3 replica** cho sẵn sàng cao, với điều kiện token bucket chuyển sang Redis dùng chung (C3) và `max_inflight` chia theo replica (≈ tổng L cho phép / số replica).
- Giả định: tải cân bằng giữa replica; W không đổi khi scale (cùng model, cùng số token ra ~32); ITPM theo key được nâng tương ứng hoặc mỗi replica có key riêng; đây là suy diễn từ số đo một replica, chưa kiểm bằng tải 60 req/s thật. Có thể giảm số replica `main-large` nếu chấp nhận dồn một phần tải sang `fallback-small` (12 slot, TTFT cơ sở 0,05 s) với chất lượng thấp hơn.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule (`submission/alerts.json`, kết quả `results/alerts.json`):

Burn = tỉ lệ lỗi / 0,01. Dữ liệu (`lab.py`, `INCIDENTS`): `fast_burn` burn 25 trong 60 phút, `slow_burn` burn 8 trong 360 phút, `blip` burn 30 trong 3 phút, `chronic` burn 2 trong 3 ngày, 6 spike burn 5 trong 1 phút, nền 0,1. % budget tiêu trong cửa sổ dài khi rule vừa đủ bắn = `burn_rate × long_window_min / 43 200`.

| Rule | Cửa sổ dài / ngắn | Ngưỡng | % budget trong cửa sổ dài | Bắt | Dự đoán delay → thực tế |
|---|---|---|---|---|---|
| page-fast (page) | 60 / 5 phút | 14,4 | 14,4 × 60 / 43 200 = **2%** | fast_burn | ≈ 35 → **34 phút** |
| page-slow (page) | 360 / 30 phút | 6 | 6 × 360 / 43 200 = **5%** | slow_burn | ≈ 269 → **273 phút** |
| ticket (ticket) | 4320 / 360 phút | 1 | 1 × 4320 / 43 200 = **10%** | chronic | ≈ 2050 → **2200 phút** |

Dự đoán delay: với sự cố burn B bắt đầu ở phút 0, burn cửa sổ dài sau t phút ≈ (B·t + 0,1·(L − t)) / L; rule bắn khi giá trị này vượt ngưỡng. Thực tế lệch vài phút vì số lỗi mỗi phút có nhiễu Gauss và lưu lượng ngày/đêm.

Vì sao không bắt nhầm: (1) `blip` qua cửa sổ 60 phút chỉ còn ≈ (30 × 3 + 0,1 × 57) / 60 ≈ 1,6 < 14,4; cửa sổ ngắn 5 phút của nó lên ~18 nhưng điều kiện VÀ chặn lại. (2) Spike qua cửa sổ ngắn 5 phút ≈ (5 + 0,4) / 5 ≈ 1,1, xa mọi ngưỡng page. (3) `chronic` burn 2 không bị pha loãng dù cửa sổ dài bao nhiêu, nên ngưỡng page-slow phải > 2 (6 > 2) còn ngưỡng ticket phải < 2 (1 < 2). (4) Ticket không bắt nhầm fast/slow: qua 4320 phút chúng chỉ còn ≈ 0,45 và 0,77 < 1.

Kết quả `summary`: page `fast_burn` và `slow_burn`, ticket `chronic` mà không page, không page `blip`, `noise_pages` = 0 (`noise` của cả ba rule đều 0). Mốc trước với rule mặc định `error-rate-5m` (5/5 phút, burn 1,0; `results/before/alerts.json`): page cả `blip` và `chronic`, không ticket `chronic`, `noise_pages` = 5, vì cửa sổ 5 phút không pha loãng gì và một spike 1 phút ở 5% đã đẩy burn 5 phút lên ~1,1 > 1,0.

Đánh đổi: page-slow chỉ bắn ở phút 273/360 của `slow_burn` (~4,5 giờ, khi 75% sự cố đã qua). Hạ ngưỡng hoặc rút cửa sổ sẽ page sớm hơn, nhưng ngưỡng phải giữ trên burn 2 của `chronic`; muốn sớm hơn mà an toàn có thể thêm một rule trung gian (ví dụ cửa sổ 2 giờ) nhưng phải kiểm lại với spike và `blip`.

**E2.** Runbook cảnh báo page nhanh (`page-fast`):

1. **Điều kiện bắn và ý nghĩa.** Burn 60 phút **và** 5 phút cùng > 14,4, tức tỉ lệ lỗi > 14,4% và đã tiêu ≥ 2% error budget 30 ngày trong 1 giờ qua. Nếu giữ nguyên, budget hết sau ~2 ngày. Mục tiêu: xác nhận trong 5 phút, giảm thiểu trong 15 phút.
2. **Xác nhận (5 phút).**
   - Gateway còn sống: `GET /readyz` của gateway; provider: `GET /healthz` và `GET /admin/stats` (đếm `e429`, `e503` theo model).
   - Log JSON của gateway (`*.requests.jsonl`), lọc 15 phút gần nhất, nhóm theo `status` và `reason`, rồi theo `model`, `tenant`. Các field: `status`, `reason`, `model`, `fallback`, `attempts`, `ttft_ms`, `tenant`, `correlation_id`.
   - Span GenAI (`*.spans.jsonl`): `status` (OK/ERROR), `http.response.status_code`, `gen_ai.response.model` (model thực sự trả lời; khác `gen_ai.request.model` khi đã fallback), `gen_ai.usage.input_tokens`, `app.tenant`, `app.attempts` để xem lỗi dồn vào model và tenant nào. `trace_id` của span chính là `correlation_id` trong log, dùng để nối hai nguồn.
3. **Phân loại theo `reason` và giảm thiểu theo thứ tự:**
   - `provider_503` / `breaker_open` dồn vào `main-large` (model chính sập hoặc lỗi cao): kiểm tra `fallback` = true đang tăng và `fallback-small` thành công. Nếu fallback chưa bật, bật `fallback_model` (bằng chứng: `outage` 0 → 1,0 ở B1). Nếu breaker đóng/mở liên tục (flapping), tăng `breaker_reset_s` để giảm probe vào model chết.
   - `provider_429` (rate limit của provider): giữ chế độ tôn trọng `retry-after` (B3); xác định tenant tiêu nhiều input token nhất và siết bucket của tenant đó; liên hệ provider xin tăng ITPM hoặc chuyển tải sang key khác.
   - `tenant_rate_limit` / `shed` tăng vọt kèm một `tenant` chiếm phần lớn request (noisy neighbour): siết `tenant_rate_per_s` của tenant đó, **không** nới `max_inflight` (C2: xếp hàng làm hỏng SLO của mọi tenant). Nếu `shed` tăng mà không có tenant nổi trội: tải tổng vượt capacity (~15–17 req/s một replica, D2) → scale provider (D3).
   - `provider_504` / TTFT tăng mà ít lỗi: provider chậm; giảm `request_timeout_s` để chuyển fallback nhanh hơn, cân nhắc chuyển một phần tải sang `fallback-small`.
   - Thay đổi cấu hình/deploy trong 1 giờ trước sự cố: rollback trước, điều tra sau.
4. **Escalate.** Sau 15 phút giảm thiểu mà burn 5 phút chưa xuống dưới 14,4; hoặc đã tiêu > 5% budget (≈ 2,5 giờ ở burn này); hoặc nguyên nhân nằm phía provider (mở ticket với provider, báo SRE lead); hoặc ảnh hưởng tới nhiều tenant trả phí (báo customer support để thông báo khách hàng).
5. **Đóng.** Cảnh báo tự tắt khi burn 5 phút về dưới 14,4. Chỉ đóng sự cố khi burn 5 phút < 1 trong ≥ 30 phút liên tục, `fallback_share` về mức bình thường (hoặc đã chấp nhận degrade có chủ đích), ghi lại timeline và budget đã tiêu, và tạo postmortem nếu đã tiêu ≥ 2% budget.

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang):

**Tóm tắt.** Ngày thứ 6 của kỳ (phút 7800 = 5 × 1440 + 600, tức 10:00 giờ mô phỏng), tỉ lệ lỗi của agent CSKH tăng lên 25% trong 60 phút, vào giờ cao điểm (~300 req/phút). Cảnh báo `page-fast` bắn sau 34 phút. Sự cố tự hết lúc 11:00.

**Tác động.** 4,66% error budget 30 ngày bị tiêu trong 1 giờ (`results/alerts.json`, `budget_consumed` = 0,0466), tức khoảng 1/21 budget cả tháng; ước lượng "lưu lượng đều" chỉ ra 3,5%, chênh lệch do sự cố rơi vào giờ cao điểm. Khoảng 1/4 khách hàng nhắn tin trong giờ đó nhận lỗi.

**Timeline (giờ mô phỏng).**
- 10:00 — tỉ lệ lỗi tăng lên 25% (phút 0).
- 10:05 — burn cửa sổ 5 phút đã vượt 14,4, nhưng burn 60 phút chưa (điều kiện VÀ chặn).
- 10:34 — burn 60 phút vượt 14,4, `page-fast` bắn, on-call nhận page (phút 34).
- 10:34–11:00 — điều tra theo runbook E2.
- 11:00 — tỉ lệ lỗi về nền 0,1%; cảnh báo tắt khi burn 5 phút xuống dưới ngưỡng.

**Nguyên nhân gốc (giả định, dữ liệu mô phỏng không ghi nguyên nhân).** Provider trả lỗi 503 cho khoảng 25% lời gọi tới `main-large` (quá tải phía provider vào giờ cao điểm). Lỗi phân bố ngẫu nhiên, đủ thấp để breaker (5 lỗi liên tiếp) không mở ổn định, nên gateway không chuyển hẳn sang fallback và lỗi lọt tới người dùng.

**Điều làm tốt.** Cảnh báo bắt được sự cố trước khi kết thúc và không có page nhiễu nào trong 30 ngày (`noise_pages` = 0). Retry có jitter và breaker (Phần B) giữ amplification thấp, không khuếch đại sự cố thành retry storm.

**Điều cần cải thiện.** Page đến ở phút 34, khi 57% sự cố đã qua: cửa sổ dài 60 phút chống nhiễu tốt nhưng chậm với sự cố burn 25. Breaker chỉ dựa vào lỗi liên tiếp nên không phản ứng với tỉ lệ lỗi cao nhưng xen kẽ. Không có dashboard hiển thị tỉ lệ lỗi theo `reason` và `model`, khiến thời gian chẩn đoán phụ thuộc vào việc đọc log thủ công.

**Action item.**
| Việc | Chủ sở hữu (vai trò) | Hạn |
|---|---|---|
| Thêm điều kiện mở breaker theo tỉ lệ lỗi trong cửa sổ trượt (ví dụ > 20% trong 30 s), bên cạnh lỗi liên tiếp | Kỹ sư gateway | 2 tuần |
| Thử thêm rule page có cửa sổ ngắn hơn (ví dụ 30/3 phút, ngưỡng cao hơn) và replay 30 ngày để kiểm nhiễu | SRE on-call lead | 1 tuần |
| Dashboard tỉ lệ lỗi theo `reason` × `model` × `tenant`, link trong runbook | Kỹ sư observability | 2 tuần |
| Làm rõ SLA và kênh escalate với provider khi lỗi 503 > 10% | SRE lead | 1 tháng |

## Ghi chú dùng AI

Công cụ: Claude Code (Anthropic), chạy trong VS Code trên máy đo. AI được dùng để: giải thích khái niệm (SLI/SLO, backoff + jitter, circuit breaker, token bucket, Little's law, burn rate); 