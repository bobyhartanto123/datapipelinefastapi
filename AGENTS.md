# AGENTS.md

## Project overview

This repository contains a small FastAPI service for two related data-pipeline
demonstrations:

- **ETL article analytics**: cleaned/scraped article records are stored in
  PostgreSQL and exposed through filtered article endpoints.
- **ELT HR attrition analytics**: raw IBM HR Attrition CSV data is assumed to be
  loaded into PostgreSQL; reporting transformations are performed in SQL when
  API queries run.

The application is currently a two-module project with environment-based
configuration. There is no package manifest, migration directory, test suite,
README, or CI configuration in the repository.

## Repository structure

```text
.
├── main.py          # FastAPI application, schemas, authentication, routes
├── db.py            # SQLAlchemy engine, table naming, DDL, CRUD/report queries
├── .env             # Local secrets and connection settings; ignored by Git
├── .gitignore       # Ignores .env, Python caches, and CSV files
├── .venv/           # Local Python 3.13 virtual environment (not a dependency lock)
└── __pycache__/     # Generated Python bytecode
```

Keep generated files, secrets, and raw/local data out of source control. The
existing `.gitignore` is intended to enforce that for `.env`, `__pycache__/`,
`.pyc`, and `.csv` files.

## Architecture and data flow

### Application layer: `main.py`

`main.py` creates the FastAPI application and defines Pydantic request/response
models. It imports database functions from `db.py`; route handlers should stay
thin and delegate persistence/reporting work to that module.

Configuration is loaded at import time through `pydantic-settings` from `.env`:

- `DATABASE_URL`
- `STUDENT_NAME`
- `INTERNAL_API_KEY`
- `JWT_SECRET`
- `JWT_EXPIRY_MINUTES` (optional, default `30`)
- `CLIENT_ID`
- `CLIENT_SECRET`

The public endpoints are `GET /` and `GET /health`. `POST /token` exchanges the
configured client credentials for an HS256 JWT. All article and attrition
reporting endpoints require either a valid `X-API-Key` header or a Bearer JWT.

### Persistence/reporting layer: `db.py`

`db.py` creates a SQLAlchemy engine from `DATABASE_URL` and uses the fixed
PostgreSQL schema `ai_engineer`. Table names are derived from `STUDENT_NAME`:

- `ai_engineer.articles_<STUDENT_NAME>`
- `ai_engineer.raw_attrition_<STUDENT_NAME>`

The article table is created by `init_db()` with a unique URL, source and
published-date indexes, and a default scrape timestamp. `save_articles()`
accepts a Pandas `DataFrame` and inserts rows idempotently with
`ON CONFLICT (url) DO NOTHING`.

Database values are parameterized. The table identifiers are interpolated from
configuration, so `STUDENT_NAME` must be treated as trusted deployment
configuration and should use a safe identifier format.

## API surface

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/` | No | Service metadata and links |
| GET | `/health` | No | Health response with UTC timestamp |
| POST | `/token` | No | Issue JWT from client credentials |
| GET | `/articles` | Yes | Filter by `source` and/or case-insensitive `title`; bounded `limit` 1–100 |
| GET | `/articles/stats` | Yes | Total articles and counts by source |
| GET | `/articles/{article_id}` | Yes | Fetch one article or return 404 |
| GET | `/attrition/summary` | Yes | Overall employee and attrition counts/rate |
| GET | `/attrition/by-department` | Yes | Department attrition and average income |
| GET | `/attrition/by-overtime` | Yes | Attrition grouped by overtime status |
| GET | `/attrition/by-tenure` | Yes | Attrition grouped into tenure buckets |
| GET | `/attrition/top-earners` | Yes | Ranked top earners per department; `limit_per_dept` 1–20 |

The reporting queries use PostgreSQL-specific features including `FILTER`,
`ILIKE`, `NULLS LAST`, `CASE`, numeric casts/rounding, and `RANK() OVER`.

## Business logic

- Article searches normalize the source filter to lowercase, search titles with
  a case-insensitive substring match, and sort newest published articles first;
  records without a publication date sort last.
- Article writes are repeat-safe because URL is unique and conflicts are
  ignored.
- Attrition rates are calculated as `Attrition = 'Yes'` divided by the relevant
  population and rounded according to each query's existing SQL/Python logic.
- Tenure is bucketed as `<2 years`, `2–5 years`, and `5+ years` with prefixed
  labels to preserve display order.
- Top earners use `RANK()` per department, so ties can produce more than the
  requested number of rows for a department.
- API-key comparison and client-credential comparison use
  `hmac.compare_digest`; JWTs contain `sub`, `iat`, `exp`, and a random `jti`.

## Dependencies and runtime assumptions

Dependencies are inferred from imports because no dependency manifest is
present:

- `fastapi`
- `uvicorn` (needed to serve the ASGI app)
- `pydantic` and `pydantic-settings`
- `PyJWT` (imported as `jwt`)
- `SQLAlchemy`
- `pandas`
- A PostgreSQL SQLAlchemy driver compatible with the value in `DATABASE_URL`
  (for example, `psycopg` or `psycopg2`)

The local `.venv/pyvenv.cfg` reports Python 3.13.13, but the environment does
not provide a reproducible dependency specification. Add/update a dependency
manifest before relying on this project in CI or production; do not commit
secrets from `.env`.

## Coding conventions

- Use Python type annotations and Pydantic models for public request and
  response contracts.
- Keep HTTP concerns, authentication, validation, and status-code decisions in
  `main.py`; keep SQL and database transaction handling in `db.py`.
- Use SQLAlchemy `text()` with bound parameters for all user-controlled values.
  Never interpolate request values into SQL strings.
- Preserve the existing PostgreSQL quoted column names for the attrition table,
  since the source dataset uses mixed-case names such as `Attrition` and
  `MonthlyIncome`.
- Use UTC-aware timestamps for API-generated times and JWT claims.
- Use `logging` for operational messages; avoid printing secrets or connection
  strings.
- Match existing response field names, including the attrition dataset's
  PascalCase fields, unless introducing a deliberate versioned API change.
- Keep endpoint functions small and use the existing dependency-injection
  pattern for authentication.

## Development guidelines

1. Create/activate a Python environment and install the dependencies listed
   above, including a PostgreSQL driver.
2. Provide a local `.env` with a reachable PostgreSQL `DATABASE_URL` and all
   required settings. Never paste or commit its values.
3. Ensure the `ai_engineer` schema and the student-specific attrition table
   exist. Call `db.init_db()` from an explicit setup/import workflow when the
   article table must be created; there is currently no startup hook or CLI.
4. Run the API with an ASGI server, for example:

   ```powershell
   uvicorn main:app --reload
   ```

5. Use `/docs` for interactive OpenAPI checks. Verify public routes, both auth
   methods, validation bounds, missing-article 404 behavior, and representative
   SQL report responses against a test database.
6. Before changing SQL, verify column names, null behavior, rounding precision,
   ordering, and whether a query remains safe for the configured table names.
7. Add automated tests and a dependency lock/manifest before making production
   changes. At minimum, isolate authentication tests from database tests and
   use a disposable PostgreSQL database for SQL integration tests.

## Known maintenance items

The source contains instructional `TODO` comments, even where the associated
implementation is already present. Review them before treating the project as
complete. In particular:

- The department route function is named `attrition_by_overtime`; the same
  Python name is later reused for the overtime route. The routes are registered
  in order, but the names should be corrected in a deliberate source change to
  avoid confusion and make introspection/debugging reliable.
- `get_current_client()` documents a `WWW-Authenticate: Bearer` header but the
  current unauthenticated exception does not set that header.
- `init_db()` is not called automatically, so deployment/setup must initialize
  the article table explicitly.
- `create_engine()` and settings loading happen at module import time; startup
  and configuration failures will prevent the application from importing.
- There are no tests, migrations, structured logging configuration, dependency
  lock file, or documented database bootstrap process in the current tree.

When addressing these items, preserve API compatibility unless the change is
intentional and documented. Do not modify source files merely to update this
guide.
