# API-key Gateway: Design (PRD)

| | |
|---|---|
| Status | Draft for review |
| Date | 2026-12-07 |
| Companion | [TRD.md](TRD.md) (how it is built) |


## 1. Problem

A small data company sells a read-only quotes API to developers. It needs a gateway that controls who can call the API and how much, reports usage it can stand behind, and keeps working correctly when run as several instances behind a load balancer.

## 2. Users

| User | Needs |
|---|---|
| Operator (company staff) | Create organizations and keys, assign and change plans, rotate and revoke keys, see any organization's usage |
| Developer (customer) | Call the API with a key, get clear errors when limited, see own usage and remaining allowance |

## 3. Scope

**In scope:** HTTP API only (Swagger UI included), organizations, plans, API keys, rate limit, monthly allowance, usage reporting, several instances behind a load balancer, one-command startup with `docker compose up`.

**Out of scope:** web dashboard, billing and payments, customer self-signup, operator user accounts and roles, real market data, multi-region, TLS termination.

## 4. Functional requirements

| ID | Requirement | Acceptance |
|---|---|---|
| F1 | Operator creates an organization on a plan | New organization is returned with its plan |
| F2 | Operator creates an API key | Plaintext key is returned once and never again |
| F3 | Developer calls `GET /v1/quote` with a key | 200 with a quote; 401 for a missing, unknown, revoked or expired key |
| F4 | Short-term rate limit | 429, code `rate_limited`, `Retry-After` in seconds |
| F5 | Monthly allowance | 429, code `quota_exceeded`, `Retry-After` until the next month starts |
| F6 | Rotate a key | New key works at once; old key keeps working for a grace period |
| F7 | Revoke a key | The next request with it is rejected by every instance |
| F8 | `GET /usage` | Usage over time, used and remaining this month, reset time |
| F9 | Operator changes a plan | Applies to the next request, with no restart |

## 5. Guarantees and how each is proven

| ID | Guarantee | Precise meaning | Proof |
|---|---|---|---|
| G1 | Limits are correct with several instances | In any interval of T seconds, an organization is admitted at most `burst + rate × T` requests; in a month, at most its quota of new requests | Concurrent tests through the load balancer against 3 instances |
| G2 | A stolen database dump reveals no usable keys | Postgres and Redis contents alone cannot produce a working key | Test dumps both stores, searches for issued secrets, and tries stored values as keys |
| G3 | Reported usage matches requests served | Every 200 has exactly one usage record; retries with the same `Idempotency-Key` count once; records survive restarts | Tests that kill and restart instances and Redis under load, with client retries |
| G4 | Limiter overhead under 10 ms p95 at 200 rps | Gateway time per request (authentication, limit check, usage record) measured inside the server | Load test with recorded results, one bottleneck fixed, re-measured |

G4 is deliberately read in the strictest way: it covers everything the gateway adds, not only the Redis call.

G3 has one unavoidable edge: if the usage record is committed and the response is then lost (crash or dropped connection), the request is counted although the client never saw it. A retry with the same `Idempotency-Key` returns the stored response without a second charge.

## 6. Assumptions and decisions

The brief is silent on these. Each is decided here and applied everywhere.

### Plans and limits

1. Limits belong to the **organization**, not the key. Otherwise creating more keys multiplies the allowance, and rotation would reset it.
2. A plan is: requests per minute, burst size, monthly quota. Seeded plans:

   | Plan | Per minute | Burst | Per month |
   |---|---|---|---|
   | free | 60 | 10 | 1,000 |
   | pro | 600 | 50 | 100,000 |
   | business | 18,000 | 600 | 10,000,000 |

3. A month is a **calendar month in UTC**.
4. Only 200 responses from `/v1/quote` use quota. Rejected and invalid requests do not, but invalid ones still use a rate-limit token.
5. `GET /usage` and admin endpoints use neither.
6. A plan change applies immediately. Usage already made this month carries over. If a downgrade puts an organization over its new quota, further calls get 429 until the month ends.
7. Both limit errors use HTTP 429 and are told apart by `code`.

### Keys

8. Keys are sent as `Authorization: Bearer <key>`; `X-API-Key` is also accepted.
9. Only a keyed hash of each key is stored. The secret used for hashing lives in the environment, never in the database.
10. Rotation issues a new key and lets the old one live for a **7-day grace period** by default (0 to 30 days, chosen per rotation).
11. Revocation is immediate and permanent. A leaked key is revoked, not rotated.

### Usage and retries

12. A usage record is written to Postgres **before** the response is sent.
13. Clients may send `Idempotency-Key`. A repeat returns the original response, is not charged quota, and does use a rate-limit token. Reusing it with different parameters is a 422.
14. Without that header, every request is a new request. The server cannot guess that two identical calls are a retry.
15. Usage records are kept indefinitely.

### Availability and access

16. If Redis or Postgres is unavailable, `/v1/quote` returns **503** with `Retry-After` (fail closed). Correct limits and accurate usage come before availability.
17. Operators authenticate with one admin token from the environment.
18. A customer reads usage with any valid key of their organization. An operator uses the admin token plus `org_id`.
19. Quotes are generated dummy data for a fixed list of symbols.

## 7. Where the brief pulls in two directions

| Tension | Resolution |
|---|---|
| Rotation must not break running systems, yet a compromised key must stop working | Two separate actions: rotate (grace period) and revoke (immediate) |
| Accurate usage needs a durable write per request, yet overhead must stay low | Write synchronously, measure, optimise without giving up durability |
| Availability is expected from several instances, yet limits must be exact | Fail closed when shared state is unreachable |
| "Fixed contract" tests call a create-key endpoint whose path and body are not given | Choose `POST /admin/keys` and confirm with the client (question 1) |

## 8. Open questions for the client

Work proceeds on the default shown unless the client says otherwise.

| # | Question | Default used |
|---|---|---|
| 1 | What exact path, request body, response fields and auth header do your tests use for key creation, `/v1/quote` and `/usage`? Do they create an organization first? | `POST /admin/orgs`, then `POST /admin/keys`; Bearer auth |
| 2 | Are limits per organization or per key? | Organization |
| 3 | Calendar month, or a billing cycle from signup date? | Calendar month, UTC |
| 4 | What are the real plan tiers and numbers? | The table in section 6 |
| 5 | When the limiter cannot be reached, do you prefer downtime or possible over-serving? | Downtime (503) |
| 6 | How long must an old key keep working after rotation? | 7 days, up to 30 |
| 7 | Is usage used for billing? How long must it be kept, and may it over-count by a few requests after a crash? | Kept indefinitely; over-count possible, under-count not |
| 8 | Do customers need their own login separate from API keys? | No |
| 9 | Should an over-quota customer be blocked, or served and billed as overage? | Blocked |

## 9. Alternatives rejected

| Alternative | Why rejected |
|---|---|
| Limits counted in each instance's memory | Wrong as soon as there is more than one instance |
| Rate limiting in nginx | Cannot express per-organization plans or monthly quotas, and counts are per nginx node |
| Sticky sessions at the load balancer | Breaks on instance restart and rebalancing; hides the sharing problem |
| Fixed-window rate limit | Allows about twice the limit across a window boundary |
| Sliding-window log | Exact, but stores one entry per request |
| Limits counted in Postgres | Every request from one organization queues on one row lock |
| bcrypt or Argon2 for keys | Slow by design and would break G4. Keys are random 256-bit values, so slow hashing adds nothing |
| Encrypting keys so they can be shown again | A stolen dump plus one secret would reveal every key |
| JWTs as API keys | Immediate revocation then needs a shared lookup anyway |
| Recording usage asynchronously (queue or background task) | Faster, but a crash loses records, which breaks G3 |
| Counting usage only in Redis | Not a durable record of what was served |
| Failing open when Redis is down | Cannot then claim limits are correct |

## 10. Milestones

| Week | Output |
|---|---|
| 1 | DESIGN.md, TRD.md, README; **design review** |
| 2 | Project skeleton, compose, CI, schema, admin endpoints, keys, quote endpoint |
| 3 | Limiter, usage, idempotency, tests for G1 to G3, baseline load test |
| 4 | Bottleneck fix and re-measurement, LIMITATIONS.md, README, walkthrough rehearsal |

## 11. Risks

| Risk | Mitigation |
|---|---|
| Client tests expect a different contract | Raise question 1 at design review |
| Synchronous durable writes miss the 10 ms target on a laptop | Load test early in week 3, not at the end |
| Load test on Windows Docker gives noisy numbers | Record hardware and settings, repeat runs, run the same way before and after |
