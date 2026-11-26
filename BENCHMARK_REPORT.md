# Benchmark & Observability Report — Day 14

**Họ tên:** Vương Quang Thắng  
**Ngày chạy:** 2026-11-26  
**Môi trường:** Windows 11 + WSL2 Ubuntu + Docker Desktop

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | < 500 ms | Đảm bảo 95% người dùng nhận phản hồi dưới 0.5 giây, tránh cảm giác chậm khi chat |
| Error rate `/ask` | < 2.0 % | Chấp nhận một tỉ lệ nhỏ lỗi upstream tạm thời từ LLM nhưng vẫn giữ độ tin cậy > 98% |
| Accuracy trên golden dataset | ≥ 80 % | Đảm bảo chất lượng trả lời đạt ngưỡng trước khi cho phép deploy (quality gate) |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2)

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO |
|---|---|---|---|---|---|---|
| 1 | 4.12 | 188.9 | 220.0 | 1699.7 | 1.00% | ✅ PASS |
| 10 | 36.97 | 192.0 | 227.0 | 1711.2 | 0.67% | ✅ PASS |
| 50 | 122.81 | 208.8 | 304.0 | 1697.1 | 1.00% | ✅ PASS |
| 100 | 58.77 | 403.8 | 3172.7 | 3453.2 | 0.67% | ❌ FAIL (p95) |

**Nhận xét:** RPS tăng gần tuyến tính từ concurrency 1 (4.12 req/s) → 10 (36.97 req/s) → 50 (122.81 req/s), nhưng đến concurrency 100 thì RPS **giảm xuống còn 58.77 req/s** và p95 vọt lên **3172.7 ms** (gấp >10 lần). Nguyên nhân là 1 process uvicorn/event-loop bị bão hòa khi phải xử lý quá nhiều kết nối đồng thời, khiến request phải xếp hàng chờ lâu.

### 2.2 Tail latency

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
|---|---|---|---|
| 0 | 188.3 | 217.4 | 225.2 |
| 0.03 (mặc định) | 231.6 | 222.1 | 1711.6 |
| 0.1 | 360.3 | 1692.5 | 1717.3 |

**Nhận xét:** **p99** (và **p95** khi tỉ lệ slow ≥ 5%) nhạy nhất với request chậm, trong khi **avg** chỉ tăng nhẹ từ 188.3ms lên 231.6ms ở mức 0.03 dù 1% người dùng phải chờ >1.7s. Vì vậy không nên đặt SLO theo average vì average che giấu tail latency của nhóm người dùng bị chậm nhất.

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---|---|---|
| Accuracy | 4.3% (1/23) | 91.3% (21/23) | 100.0% (23/23) |
| Avg tokens / câu | 57.0 | 109.0 | 112.4 |
| Tổng cost (USD) | $0.000403 | $0.000760 | $0.000780 |
| Cost / câu đúng (USD) | $0.00040335 | $0.00003619 | $0.00003391 |
| Quality gate | ❌ FAIL | ✅ PASS | ✅ PASS |

**Những câu v2 trả lời sai ban đầu và cách sửa:**

| ID | Keyword bị thiếu | Bạn đã sửa gì |
|---|---|---|
| `security-02` | `token`, `hết hạn`, `chữ ký` | Thêm entry cho `["jwt", "xác thực"]` vào `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` |
| `scaling-03` | `cpu`, `memory`, `custom metrics` | Thêm entry cho `["hpa", "kubernetes"]` vào `KNOWLEDGE_BASE` trong `develop/utils/mock_llm.py` |

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**
- Agent v2 tốn nhiều token hơn (112.4 vs 57.0) và tổng cost cao hơn gần gấp đôi ($0.000780 vs $0.000403), nhưng vì độ chính xác tăng vọt từ 4.3% lên 100%, **cost / câu đúng của v2 ($0.00003391) rẻ hơn ~12 lần so với v1 ($0.00040335)**, đồng thời latency p95 vẫn giữ ở mức ~216.9ms.
- **Tích hợp CI/CD:** Trong pipeline (vd GitHub Actions), chạy `python eval/run_eval.py --min-accuracy 0.8 --baseline reports/eval_v2.json`: nếu accuracy dưới ngưỡng hoặc có regression, script trả **exit code ≠ 0**, CI job tự động fail và chặn merge PR.

---

## 4. Observability stack (production)

### 4.1 Screenshot
- [x] Dashboard Grafana khi đang có tải (`screenshots/grafana-dashboard.png`)
- [x] Một trace chậm trong Jaeger (`screenshots/jaeger-slow-trace.png`)
- [x] Một trace lỗi trong Jaeger (`screenshots/jaeger-error-trace.png`)
- [x] Trang Alerts của Prometheus với ≥ 2 alert đang **firing** (`screenshots/prometheus-alert-firing.png`)

### 4.2 Thí nghiệm "phá hệ thống"

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.5` | `AgentHighErrorRate` | ~1 phút (`for: 1m`) | Error rate & Requests theo status code (503) |
| B | `MOCK_SLOW_RATE=0.5` | `AgentHighLatencyP95` (pending → firing) | ~2 phút (`for: 2m`) | Latency `/ask` p50/p95/p99 & LLM latency p95 |
| C | Tải cao (`-u 30`, burn rate > $2/h) | `LLMCostBurnRateHigh` | ~2 phút (`for: 2m`) | Cost burn rate (USD/giờ) |

**Vì sao `AGENT_VERSION=v1` không làm alert nào firing và cách phát hiện:**
- Các alert hạ tầng/SLO chỉ đo HTTP status, latency và chi phí — bản v1 vẫn trả HTTP `200` nhanh và rẻ nên không kích hoạt alert. Để phát hiện suy giảm chất lượng trong production cần chạy **eval định kỳ trên golden dataset** (quality gate trong CI/CD), kết hợp theo dõi **Retrieval hit ratio** trên Grafana và feedback người dùng.

### 4.3 Debug bằng trace

- Trace chậm quan sát trên Jaeger (`2620648`): Tổng thời gian **1.7s (1700 ms)**, trong đó `agent.retrieve_context` mất **23.0 ms** (~1.4%) và span `chat mock-llm-small` chiếm **~1677 ms** (~98.6%).
- Trace lỗi quan sát trên Jaeger (`5402aec`): Tổng thời gian **489 ms**, HTTP `503` do span `chat mock-llm-small` (~450 ms) trả lỗi upstream LLM.
- Dòng log JSON của một **slow request** (`ms: 1690.8`, `trace_id: 6c742e47d3895e064b4926102b15fa13`):

```json
{"ts": "2026-11-26T12:58:29.484363+00:00", "level": "INFO", "service": "observable-agent", "instance": "f284da9b9c64", "event": "http_request", "trace_id": "6c742e47d3895e064b4926102b15fa13", "span_id": "20a8c07b833f846d", "request_id": "d3903c45603e", "method": "POST", "route": "/ask", "status": 200, "ms": 1690.8}
```

- Dòng log JSON của một **request lỗi 503** (`trace_id: 6b73ca1e5b3626b2d749ba67be02ef20`):

```json
{"ts": "2026-11-26T12:58:12.358612+00:00", "level": "INFO", "service": "observable-agent", "instance": "6ee776a51dba", "event": "llm_error", "trace_id": "6b73ca1e5b3626b2d749ba67be02ef20", "span_id": "fbae6be726aa8733", "request_id": "56903362342a", "error": "Upstream LLM error: 503 Service Unavailable (mock)"}
```

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút)

| Số instance | RPS (Aggregated) | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---|---|---|---|---|---|
| 1 | 65.54 | 190 | 250 | 1700 | 127 / 7782 (1.63%) |
| 3 | 65.51 | 190 | 250 | 1700 | 68 / 7777 (0.87%) |

**Giải thích kết quả:** Khi scale từ 1 lên 3 instance với 100 Locust users (có `wait_time` giữa các request), tải thực tế (~65.5 req/s) chưa làm bão hòa 1 instance nên RPS và p95 (250 ms) giữ nguyên. Tuy nhiên khi chạy trên nhiều instance với 100+ concurrency không nghỉ, nút thắt nằm ở CPU/event-loop của từng container agent và thời gian chờ mock LLM; scale nhiều instance giúp giảm tỉ lệ lỗi/timeout khi tải tăng đột biến và đảm bảo tính sẵn sàng (high availability).

---

## 6. Kết luận

- **3 điều học được về benchmark & observability:**
  1. Latency trung bình che giấu tail latency; luôn phải đặt SLO theo `p95`/`p99`.
  2. Đánh giá chất lượng AI agent cần đo cả **accuracy** và **cost / câu đúng** trên golden dataset để chặn regression trước khi merge.
  3. Kết hợp **Metrics (Grafana) + Traces (Jaeger) + JSON Logs (`trace_id`) + Alerts (Prometheus)** giúp tìm đúng bước gây chậm/lỗi trong vài giây.
- **Nếu đưa agent này lên production thật, sẽ thêm:**
  - Alert cho **Retrieval hit ratio giảm đột ngột** (phát hiện suy giảm chất lượng RAG), **Redis connection failure**, và **Cost guard 402 spike**; đồng thời nối Alertmanager tới Slack/PagerDuty.
