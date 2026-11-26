# Day 14 Lab — Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found in `01-localhost-vs-production/develop/app.py`
1. **Hardcode secrets trong source code** (dòng 17–18): `OPENAI_API_KEY = "sk-hardcoded-fake-key-never-do-this"` và `DATABASE_URL = "postgresql://admin:password123@localhost:5432/mydb"`. Nếu push lên GitHub sẽ bị lộ secret ngay lập tức.
2. **Không có config management qua biến môi trường** (dòng 21–22): `DEBUG = True`, `MAX_TOKENS = 500` bị gắn cứng, không thể đổi cấu hình theo môi trường (dev/staging/prod) mà không sửa code.
3. **Dùng `print()` thay vì structured logging và log cả secret** (dòng 33–34, 38): `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")` vừa khó tổng hợp log trên cloud vừa làm lộ API key ra stdout.
4. **Không có health check endpoint** (`/health`, `/ready`): nền tảng cloud/load balancer không biết khi nào service sống hoặc sẵn sàng nhận traffic.
5. **Bind cứng `host="localhost"`, `port=8000` và bật `reload=True`** (dòng 49–54): `localhost` chỉ nhận kết nối nội bộ (không chạy được trong Docker/cloud), `port=8000` không đọc từ biến môi trường `PORT`, còn `reload=True` gây tốn tài nguyên và không ổn định trên production.
6. **Không có graceful shutdown**: khi nhận tín hiệu dừng (SIGTERM), process ngắt ngang request đang xử lý.

### Exercise 1.2: Kết quả gọi bản `develop`
Lệnh đã chạy:
```bash
curl -X POST "http://localhost:8000/ask?question=Hello"
```
Kết quả trả về:
```json
{"answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận."}
```

### Exercise 1.3: Bảng so sánh `develop` vs `production`

| Feature | Develop (`develop/app.py`) | Production (`production/app.py`) | Why Important? |
| --- | --- | --- | --- |
| **Config & Secrets** | Hardcode `OPENAI_API_KEY`, `DATABASE_URL`, `DEBUG`, `MAX_TOKENS` | Đọc qua `config.settings` từ biến môi trường | Tách biệt code và config (12-Factor), không lộ secret khi push Git, dễ đổi theo môi trường |
| **Logging** | `print("[DEBUG] ...")`, in cả `OPENAI_API_KEY` | `logging` với format JSON (`{"time":...,"level":...,"msg":...}`) | Dễ parse/tìm kiếm trên hệ thống log (Loki, Datadog), không làm lộ thông tin nhạy cảm |
| **Network & Port** | `host="localhost"`, `port=8000`, `reload=True` | Đọc `settings.port` từ env `PORT`, bind `0.0.0.0`, tắt `reload` | Container và cloud (Railway/Render) yêu cầu bind `0.0.0.0` và dùng `PORT` do nền tảng cấp |
| **Health Check** | Không có | Có `/health` (liveness) và `/ready` (readiness flag `is_ready`) | Load balancer và orchestrator biết khi nào instance sống và sẵn sàng nhận traffic |
| **Lifecycle / Shutdown** | Không có | Dùng `@asynccontextmanager async def lifespan(app)` | Đóng kết nối an toàn và chờ request đang chạy hoàn tất trước khi tắt |

**Ví dụ dòng code đã được sửa:**
- `develop/app.py` (dòng 33–34): `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")`
- `production/app.py` (dòng 28–31): dùng `logging.basicConfig(..., format='{"time":"%(asctime)s","level":"%(levelname)s","msg":"%(message)s"}')` và không log secret.

---

## Part 2: Docker

### Exercise 2.1: Dockerfile questions (`02-docker/develop/Dockerfile`)
1. **Base image:** `python:3.11-slim` (nhẹ hơn bản `python:3.11` đầy đủ nhưng vẫn có đủ thư viện chuẩn để chạy Python).
2. **Working directory:** `/app` (`WORKDIR /app`).
3. **Vì sao `COPY requirements.txt` đứng trước `COPY . .`:** Để tận dụng **Docker layer cache**. Khi chỉ sửa code mà không đổi `requirements.txt`, Docker dùng lại layer `pip install` đã cache, giúp build nhanh hơn rất nhiều.
4. **`CMD`:** Chạy `uvicorn` / `python app.py` lắng nghe trên `0.0.0.0:8000` để nhận kết nối từ bên ngoài container.

### Exercise 2.2: Kết quả gọi container `develop`
- Chạy `docker run -d --name test-dev -p 8000:8000 my-agent:develop` và gọi `POST /ask?question=What+is+Docker` thành công.

### Exercise 2.3: So sánh kích thước image (`docker images my-agent`)
- **Develop (`my-agent:develop`):** `1.67 GB` (1670 MB disk usage / 426 MB content size)
- **Production (`my-agent:advanced`):** `240 MB` (57.4 MB content size)
- **Chênh lệch:** Giảm **~85.6%** (multi-stage build chỉ copy thư viện đã cài ở stage `builder` sang stage `runtime`, loại bỏ `gcc` và build tools).
- **Lý do không chạy bằng user `root`:** Áp dụng nguyên tắc đặc quyền tối thiểu (*least privilege*) — dùng `USER appuser` để nếu ứng dụng bị khai thác lỗ hổng, kẻ tấn công cũng không có quyền `root` trong container.

### Exercise 2.4: Docker Compose stack (`02-docker/production/`)
- **Sơ đồ các service:**
  `Client → Nginx (cổng 80) → Agent (FastAPI) → Redis (cache/state) + Qdrant (vector DB)`
- **Kết quả test qua Nginx (`curl http://localhost/health`):**
  ```json
  {"status":"ok","uptime_seconds":1.3,"version":"2.0.0","timestamp":"2026-11-26T08:21:50.536323"}
  ```

---

## Part 4: API Security

### Exercise 4.1–4.3: Kết quả test Auth & Rate Limit (`curl -i`)

**1. Gọi không có `X-API-Key` (`04-api-gateway/develop`):**
```http
HTTP/1.1 401 Unauthorized
content-type: application/json

{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}
```

**2. Gọi có `X-API-Key` hợp lệ (`04-api-gateway/develop`):**
```http
HTTP/1.1 200 OK
content-type: application/json

{"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận."}
```

**3. Test JWT (`/auth/token`, user `student`) + Rate limit 10 req/phút (`04-api-gateway/production`):**
- Request 1 → 10: `HTTP/1.1 200 OK`
- Request 11 → 12: `HTTP/1.1 429 Too Many Requests`

### Exercise 4.4: Cách làm Cost Guard & vì sao cần cả Rate Limit lẫn Cost Guard
- **Rate limit** bảo vệ **tốc độ** (số request/phút) để chống spam/DDoS, nhưng không chặn được trường hợp mỗi request gửi prompt quá dài hoặc gọi liên tục trong giới hạn để đốt tiền LLM.
- **Cost guard** bảo vệ **ngân sách** (ví dụ `DAILY_BUDGET_USD` / `MONTHLY_BUDGET_USD`): trước khi gọi LLM, kiểm tra tổng chi phí đã dùng (lưu trong Redis); nếu vượt ngân sách thì trả `402 Payment Required`. Sau mỗi lần gọi LLM thành công, cộng dồn chi phí vào Redis.

---

## Part 5: Scaling & Reliability

### Exercise 5.1–5.5: Health Check, Graceful Shutdown & Stateless Scaling
- **Liveness (`/health`) vs Readiness (`/ready`):**
  - `/health` kiểm tra process còn sống (luôn trả `200` khi app chạy, kể cả khi Redis tạm mất kết nối, để tránh bị restart oan).
  - `/ready` kiểm tra app đã sẵn sàng nhận traffic chưa (ví dụ ping Redis thành công → `200`, mất Redis → `503` để Load Balancer tạm ngừng gửi request tới instance đó).
- **Vì sao state trong RAM hỏng khi chạy nhiều instance:** Mỗi instance có bộ nhớ RAM riêng. Nếu lưu lịch sử hội thoại trong RAM, request 1 vào `instance A` nhưng request 2 được Nginx chuyển sang `instance B` sẽ bị mất ngữ cảnh.
- **Graceful shutdown:** Khi nhận tín hiệu `SIGTERM` (lúc deploy/restart/scale down), app ngừng nhận request mới, đợi các request in-flight xử lý xong rồi mới đóng kết nối và thoát với exit code `0`, tránh rớt request của người dùng.
- **Kết quả chạy `docker compose -p k5-day14-scaling up -d --build --scale agent=3` và `python3 test_stateless.py`:**
  - 5 request được Nginx phân phối qua cả 3 instance: `instance-91fda5`, `instance-065767`, `instance-77b78c`.
  - Lịch sử hội thoại (10 messages) được lưu tập trung trong **Redis** nên vẫn bảo toàn đầy đủ xuyên suốt 3 instance (`✅ Session history preserved across all instances via Redis!`).

---

## Part 6: Final Project (`06-lab-complete/`)

### Kết quả `python3 check_production_ready.py`
```text
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 43/43 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
```

---

## Part 3: Cloud Deployment

### Exercise 3.1: Railway Deployment (Agent Part 6)
- **Public URL:** `https://labday14-production.up.railway.app`
- **Kết quả 4 lệnh tự kiểm:**
  - `GET /health` → `200`
  - `GET /ready` → `200` (đã kết nối Redis trên Railway)
  - `POST /ask` (không có `X-API-Key`) → `401`
  - `POST /ask` (có `X-API-Key`) → `200`
- **Screenshots:** `screenshots/dashboard.png`, `screenshots/running.png`, `screenshots/test.png` (chi tiết trong [DEPLOYMENT.md](DEPLOYMENT.md)).

### Exercise 3.2: So sánh `railway.toml` và `render.yaml`
- **Cấu trúc & cú pháp:** `railway.toml` dùng định dạng **TOML**, tập trung cấu hình build (`builder = "DOCKERFILE"`, `dockerfilePath`) và deploy (`healthcheckPath`, `restartPolicyType`), còn biến môi trường và Redis thường nối trực tiếp trên Railway Dashboard.
- **`render.yaml`:** dùng định dạng **YAML** (Blueprint IaC), khai báo đầy đủ cả `services` (`type: web`, `runtime: docker`, `healthCheckPath`) lẫn danh sách `envVars` ngay trong file (hỗ trợ `generateValue: true` để tự sinh secret hoặc `sync: false` để nhập tay trên dashboard).

### Exercise 3.3: Cloud Run CI/CD Pipeline (`03-cloud-deployment/production-cloud-run/`)
- Pipeline trong `cloudbuild.yaml` đi qua các bước tự động: **(1)** Build Docker image từ source và gắn tag theo commit SHA → **(2)** Push image lên Artifact Registry / Container Registry → **(3)** Deploy image mới lên **Google Cloud Run** (hoặc áp dụng cấu hình `service.yaml` với min/max instances, memory, env vars từ Secret Manager).

---

## AI Log
- **CP1 (Part 1):** Dùng AI hỗ trợ đối chiếu `01-localhost-vs-production/develop/app.py` và `production/app.py`, tổng hợp bảng so sánh vào `MISSION_ANSWERS.md` dựa trên kết quả `curl` đã tự chạy thực tế.
- **CP2 (Part 2):** Dùng AI hỗ trợ tổng hợp số đo `docker images my-agent` và kết quả test Compose stack vào `MISSION_ANSWERS.md`.
- **CP3 (Part 4):** Dùng AI hỗ trợ tổng hợp kết quả `401`/`200`/`429` đã tự chạy và giải thích cơ chế Cost Guard vào `MISSION_ANSWERS.md`.
- **CP4 (Part 5):** Dùng AI hỗ trợ tổng hợp giải thích `/health` vs `/ready` và kết quả `test_stateless.py` trên 3 instance vào `MISSION_ANSWERS.md`.
- **CP5 (Part 6):** Dùng AI hỗ trợ hoàn thiện các `TODO` trong `06-lab-complete/` (`app/*.py`, `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `.env.example`, `railway.toml`, `render.yaml`) và tự chạy `python3 check_production_ready.py` đạt `PASS 12/12` (43/43 checks).
- **CP6 (Part 3):** Tự deploy `06-lab-complete/` lên Railway kèm Redis, chạy 4 lệnh tự kiểm thành công (`200/200/401/200`); dùng AI hỗ trợ tạo `DEPLOYMENT.md` và tổng hợp phần so sánh `railway.toml` vs `render.yaml`, Cloud Run pipeline vào `MISSION_ANSWERS.md`.
