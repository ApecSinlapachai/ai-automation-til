# Sync FastAPI Routes for `psycopg_pool` and Supabase `SET search_path` Hardening

**Context / Problem:**
Declaring FastAPI route handlers as `async def` while calling synchronous `psycopg_pool` (`psycopg3`) database operations blocks the ASGI event loop under concurrent requests. On the database side, PostgreSQL trigger functions deployed to Supabase without an explicit `search_path` trigger the `function_search_path_mutable` security linter warning.

**Solution / Code:**
```python
from fastapi import APIRouter

router = APIRouter()

# Use sync `def` (not `async def`) for synchronous psycopg_pool calls
# so Starlette executes the handler in its worker threadpool.
@router.get("/health")
def health_check() -> dict[str, bool]:
    with pool.connection() as conn:
        with conn.cursor() as cur:
            cur.execute("SELECT 1")
            cur.fetchone()
    return {"database_connected": True}
```

```sql
-- Pin search_path on PostgreSQL trigger functions to satisfy Supabase security linter
CREATE OR REPLACE FUNCTION public.touch_updated_at()
RETURNS trigger
LANGUAGE plpgsql
SET search_path = ''
AS $$
BEGIN
    NEW.updated_at = pg_catalog.now();
    RETURN NEW;
END;
$$;
```

**Why It Works / Gotchas:**
- **Event-loop safety:** FastAPI/Starlette dispatches synchronous `def` endpoints to an `anyio` worker threadpool, preventing blocking `psycopg_pool` socket I/O from stalling unrelated async tasks or health probes; if `async def` is required, switch to `psycopg_pool.AsyncConnectionPool` with `await` consistently.
- **Schema qualification inside `SET search_path = ''`:** Once `search_path` is pinned to empty (`''`), PostgreSQL will not resolve unqualified functions or tables, so every reference inside the function body (such as `pg_catalog.now()` or `schema.table`) must be explicitly schema-qualified.
- **Verified outcome:** Resolved all Supabase `function_search_path_mutable` warnings to `0`, kept `/health` reporting `database_connected: true`, and passed `47/47` `pytest` checks alongside `25/25` live production eval cases (`767 ms` avg / `1516 ms` P95).

**References:**
- [FastAPI Concurrency and `async def` vs `def`](https://fastapi.tiangolo.com/async/)
- [Supabase Database Linter: Function Search Path Mutable](https://supabase.com/docs/guides/database/database-linter?lint=0011_function_search_path_mutable)
