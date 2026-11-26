
# Deployment Information

## Public URL
https://labday14-production.up.railway.app

## Platform
Railway

## Test Commands

### Health Check & Readiness
```bash
curl https://labday14-production.up.railway.app/health
# Expected: {"status":"ok"} (200)

curl https://labday14-production.up.railway.app/ready
# Expected: {"status":"ready"} (200)
```

### API Test (Authentication)
```bash
# Without API key -> 401
curl -X POST https://labday14-production.up.railway.app/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'

# With API key -> 200
curl -X POST https://labday14-production.up.railway.app/ask \
  -H "X-API-Key: <YOUR_AGENT_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "test", "question": "Hello"}'
```

## Environment Variables Set
- `PORT` (injected automatically by Railway)
- `REDIS_URL` (referenced from Railway Redis service)
- `AGENT_API_KEY` (set in Railway Variables)
- `ENVIRONMENT`

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
