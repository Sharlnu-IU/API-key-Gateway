# API-key Gateway: Technical Requirements (TRD)

Status: draft for review, 2026-12-07. Requirements and decisions are in [DESIGN.md](DESIGN.md).

## 1. Architecture

```
            client
              |
        nginx (load balancer)
        /     |     \
     api-1  api-2  api-3      FastAPI, stateless
        \     |     /
      Redis          Postgres 15
  (limit state)   (orgs, plans, keys, usage)
```

| Component | Responsibility |
|---|---|
| nginx | Round-robin across instances. No retries of requests upstream |
| api (3 replicas) | Authentication, limits, usage records, admin and usage endpoints. No state that affects correctness |
| Redis | Token buckets and monthly counters, updated atomically. AOF on, `appendfsync always` |
| Postgres | Source of truth for configuration and for usage |
| migrate | One-off container running `alembic upgrade head` before the api starts |

## 2. Stack

| Area | Choice |
|---|---|
| Language | Python 3.11 |
| Web | FastAPI, Uvicorn |
| Database | SQLAlchemy 2 (async) with asyncpg, Alembic |
| Redis client | redis-py (asyncio), limiter logic in a Lua script |
| Settings | pydantic-settings |
| Dependencies | uv with a lock file |
| Quality | pytest, ruff, mypy `--strict`, no inline suppressions |
| Load test | k6 in a compose profile |

## 3. Layout

```
app/
  main.py          app factory
  config.py        settings
  db.py            engine and sessions
  models.py        SQLAlchemy models
  keys.py          generate, hash, verify
  auth.py          API key and admin dependencies
  limiter/         limiter.py, limiter.lua
  usage.py         record and aggregate
  routes/          quote.py, usage.py, admin.py, health.py
alembic/
tests/             unit/, integration/
loadtest/          k6 scripts, results
nginx/
docker-compose.yml
```

## 4. Data model

All timestamps are `timestamptz` in UTC. IDs are UUIDs unless noted.

| Table | Columns | Notes |
|---|---|---|
| `plans` | `id`, `name` unique, `requests_per_minute`, `burst`, `monthly_quota` | All three numbers > 0 |
| `organizations` | `id`, `name` unique, `plan_id` FK, `created_at` | |
| `api_keys` | `key_id` text PK, `org_id` FK, `key_hash` bytea, `pepper_version`, `created_at`, `expires_at` null, `revoked_at` null, `rotated_to` null | No plaintext |
| `usage_events` | `id` bigserial, `org_id`, `key_id`, `period` (`YYYY-MM`), `occurred_at`, `symbol`, `idempotency_key` null, `response` jsonb null | Append-only |

Indexes on `usage_events`: `(org_id, occurred_at)`, `(org_id, period)`, and unique `(org_id, idempotency_key)` where the key is not null. `response` is stored only when an idempotency key was sent.

## 5. API keys

Format: `qk_<key_id>_<secret>`, where `key_id` is 12 random characters (public, used for lookup) and `secret` is 32 random bytes from `secrets`, base62 encoded so it contains no `_`.

- Stored: `HMAC-SHA256(pepper, full_key)`. The pepper comes from `KEY_PEPPER` in the environment.
- Verify: parse, load the row by `key_id`, compare with `hmac.compare_digest`, then check `revoked_at` and `expires_at`.
- All failures return the same 401 body.
- Keys are never logged. Logs show `key_id` only.
- `pepper_version` allows a new pepper for new keys while old keys still verify.
- No key caching in the first version, so revocation takes effect on the next request on every instance.

**Rotation:** in one transaction, lock the old key row, insert the new key, set the old key's `expires_at = now + grace` and `rotated_to`. Rotating a key that is revoked, expired or already rotated returns 409.

## 6. API

Errors share one shape:

```json
{"error": {"code": "rate_limited", "message": "Rate limit exceeded", "retry_after": 3}}
```

### Developer endpoints

`GET /v1/quote?symbol=ACME` (`symbol` optional, default `ACME`)

```json
{"symbol": "ACME", "price": "123.45", "currency": "USD", "as_of": "2026-12-22T10:00:00Z"}
```

Response headers: `RateLimit-Limit` (burst size), `RateLimit-Remaining`, `X-Quota-Limit`, `X-Quota-Remaining`.

| Status | code | When |
|---|---|---|
| 401 | `invalid_key` | Missing, unknown, revoked or expired |
| 404 | `unknown_symbol` | Symbol not in the list |
| 422 | `idempotency_mismatch` | Same `Idempotency-Key`, different parameters |
| 429 | `rate_limited` | Bucket empty; `Retry-After` until one token is available |
| 429 | `quota_exceeded` | Month used up; `Retry-After` until the 1st, 00:00 UTC |
| 503 | `unavailable` | Redis or Postgres unreachable; `Retry-After: 1` |

`GET /usage?from=&to=&granularity=day|hour` (API key, or admin token plus `org_id`). Default range is the current month; maximum 90 days.

```json
{
  "org_id": "...",
  "plan": "pro",
  "period": "2026-12",
  "quota": 100000,
  "used": 4210,
  "remaining": 95790,
  "resets_at": "2027-01-01T00:00:00Z",
  "series": [{"start": "2026-12-22T00:00:00Z", "requests": 310}]
}
```

### Operator endpoints (admin token)

| Method and path | Body | Result |
|---|---|---|
| `GET /admin/plans` | | Plans |
| `POST /admin/orgs` | `{"name", "plan"}` | 201, organization |
| `PATCH /admin/orgs/{org_id}` | `{"plan"}` | 200, organization |
| `POST /admin/keys` | `{"org_id"}` | 201, `{"key_id", "api_key", "org_id", "created_at"}` |
| `POST /admin/keys/{key_id}/rotate` | `{"grace_seconds"}` optional | 201, new key and old key's `expires_at` |
| `POST /admin/keys/{key_id}/revoke` | | 200, idempotent |

`GET /healthz` (process alive) and `GET /readyz` (Postgres and Redis reachable).

## 7. Request flow for `GET /v1/quote`

1. Authenticate the key; load organization and plan (one query).
2. If `Idempotency-Key` is present, look for an existing record. A match means this is a replay.
3. Validate the symbol.
4. Run the limiter script. Quota is consumed only for a valid, non-replay request.
5. Denied: return 429. Replay: return the stored response. Invalid symbol: return 404.
6. Build the quote and insert the usage record (`ON CONFLICT DO NOTHING` on the idempotency key). Commit.
7. On conflict (two identical requests at once): give the quota unit back and return the stored response.
8. On insert failure: give the quota unit back and return 503.
9. Return 200.

## 8. Limiter

One Lua script per request, so the check and the update are atomic across all instances.

- Keys: `bucket:{org_id}` (tokens, last refill time) and `quota:{org_id}:{YYYY-MM}` (count).
- Inputs: refill rate, burst, monthly quota, whether to consume quota. Plan values are passed on every call, so a plan change needs no cache flush.
- Time for the bucket comes from Redis `TIME`, so instance clock differences do not matter.
- The month is computed once by the instance and used for both the Redis key and the usage record.

```
tokens = min(burst, stored_tokens + elapsed * rate)
if tokens < 1                      -> rate_limited, retry = (1 - tokens) / rate
if consume_quota:
    if quota key missing           -> unseeded
    if used >= monthly_quota       -> quota_exceeded
    used += 1
tokens -= 1                        -> ok
```

A denied request changes neither counter. `Retry-After` is rounded up to whole seconds.

**Seeding:** on `unseeded` (new month, or Redis data lost), the instance counts `usage_events` for that organization and period, writes it with `SET NX` and a 40-day expiry, and runs the script again.

**Failure:** Redis calls have a short timeout (100 ms) and are not retried automatically. A retry after a timeout could consume twice.

## 9. Configuration

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection |
| `REDIS_URL` | Redis connection |
| `KEY_PEPPER` | Key hashing secret |
| `ADMIN_TOKEN` | Operator authentication |
| `DEFAULT_ROTATION_GRACE_SECONDS` | Default 604800 |

The app refuses to start if a secret is missing. `.env.example` holds development-only values.

## 10. Testing

Integration tests run against real Postgres and Redis. No fakes for either.

| Guarantee | Test |
|---|---|
| G1 | Far more concurrent requests than the quota through nginx: successes equal the quota exactly. Burst test: successes stay within `burst + rate × elapsed`. Confirm all 3 instances served traffic |
| G2 | Issue keys, run `pg_dump` and dump Redis; no key or secret appears; stored hashes are rejected when used as keys |
| G3 | Load with a unique `Idempotency-Key` per request, retried until success, while killing instances and restarting Redis: recorded usage equals the number of distinct keys |
| G4 | k6 load test (section 11) |

Also covered: rotation grace and expiry, revocation on all instances, plan upgrade and downgrade, month rollover (injected clock), Redis down and Postgres down, Redis data loss and re-seeding.

## 11. Performance measurement

- **Metric:** server-side time for authentication, limiter and usage insert, each timed separately and in total. Exposed in a `Server-Timing` header and collected by k6.
- **Load:** constant 200 requests per second for 5 minutes after a 30-second warm-up, through nginx, using the `business` plan so that 429s do not flatter the numbers. A second run spreads load over many organizations.
- **Report:** p50, p95, p99, error rate, achieved rate, hardware and configuration. Results are committed under `loadtest/results/`.
- **Target:** total gateway overhead p95 under 10 ms.
- **Bottleneck:** chosen from the measurements, then fixed and re-measured under identical settings. Candidates to check, not yet confirmed: commit latency of the usage insert, the key lookup query, connection pool waits, the Redis fsync policy. Any fix must keep G1 to G3.

## 12. CI

GitHub Actions on every push and pull request: `ruff check`, `ruff format --check`, `mypy`, check for inline suppressions, unit and integration tests with Postgres 15 and Redis services, and a compose smoke test with 3 instances that runs the G1 test. The full load test runs manually, because shared CI runners give unreliable timings.

## 13. Known limits (to be expanded in LIMITATIONS.md)

- Redis is a single point of failure; when it is down, the quote API is down.
- A crash between the limiter and the commit leaves the quota counter higher than recorded usage, so a customer can lose a few requests of allowance. There is no automatic reconciliation.
- A commit that succeeds but reports failure gives the quota unit back although usage was recorded.
- A response lost after commit is counted.
- Rate-limit state restarts full if Redis data is lost.
- Clock differences between instances can shift the month boundary slightly.
- Requests with invalid keys are not rate limited.
- One shared admin token: no per-operator audit trail.
- Losing `KEY_PEPPER` invalidates every key. A leak of both the pepper and the database still does not reveal keys, but would let someone with database write access forge them.
- `usage_events` grows without bound.
