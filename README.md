# API-key Gateway

Controls who can call a read-only quotes API, and how much: API keys, per-plan rate limits and monthly allowances, and usage reporting, across several instances behind a load balancer.

> **Status: design stage.** No code exists yet. The commands below describe the intended setup and will not work until the implementation is in place.

## Documents

| File | Contents |
|---|---|
| [DESIGN.md](DESIGN.md) | Requirements, assumptions, open questions, rejected alternatives |
| [TRD.md](TRD.md) | Architecture, data model, API, limiter, testing and measurement |
| `LIMITATIONS.md` | How the system can still fail (planned) |

## Stack

Python 3.11, FastAPI, SQLAlchemy 2, Alembic, Postgres 15, Redis, nginx, pytest, ruff, mypy, k6.

## Quick start (planned)

```powershell
Copy-Item .env.example .env
```

```powershell
docker compose up --build
```

The API is served through the load balancer at `http://localhost:8080`, with interactive docs at `/docs`.

## Usage (planned)

Set the admin token to the value in your `.env`:

```powershell
$admin = @{ Authorization = "Bearer $env:ADMIN_TOKEN" }
```

Create an organization:

```powershell
$org = Invoke-RestMethod -Method Post http://localhost:8080/admin/orgs -Headers $admin -ContentType application/json -Body '{"name":"acme","plan":"free"}'
```

Create a key (shown only once):

```powershell
$key = Invoke-RestMethod -Method Post http://localhost:8080/admin/keys -Headers $admin -ContentType application/json -Body (@{ org_id = $org.id } | ConvertTo-Json)
```

Get a quote:

```powershell
Invoke-RestMethod http://localhost:8080/v1/quote -Headers @{ Authorization = "Bearer $($key.api_key)" }
```

See usage and remaining allowance:

```powershell
Invoke-RestMethod http://localhost:8080/usage -Headers @{ Authorization = "Bearer $($key.api_key)" }
```

## Behaviour worth knowing

- Over a limit you get **429** with `Retry-After`; the error `code` is `rate_limited` or `quota_exceeded`.
- Send an `Idempotency-Key` header so that retries are not charged twice.
- Rotating a key keeps the old one working for 7 days by default. Revoking stops a key immediately.
- If Redis or Postgres is unavailable, the quote endpoint returns **503**.

## Development (planned)

```powershell
uv sync
```

```powershell
uv run ruff check .
```

```powershell
uv run mypy app tests
```

Integration tests need Postgres and Redis:

```powershell
docker compose up -d postgres redis
```

```powershell
uv run pytest
```

Load test:

```powershell
docker compose --profile loadtest run --rm k6
```
