# Multi-App Schema Isolation on Shared Supabase with PgBouncer Transaction Pooling

**Context / Problem:**
Sharing a single free-tier Supabase PostgreSQL 16 instance across multiple independent applications risks table name collisions in `public.*`, unintended PostgREST API exposure via `anon` or `authenticated` roles, and prepared-statement errors when connecting through Supabase's PgBouncer Transaction Pooler (`port 6543`).

**Solution / Code:**
```sql
-- Dedicated schema isolated from PostgREST public roles
CREATE SCHEMA IF NOT EXISTS screen_to_sop;

REVOKE ALL ON SCHEMA screen_to_sop FROM PUBLIC, anon, authenticated;
REVOKE ALL ON ALL TABLES IN SCHEMA screen_to_sop FROM PUBLIC, anon, authenticated;
```

```python
from psycopg_pool import ConnectionPool

# Transaction Pooler (port 6543) requires disabling automatic prepared statements
pool = ConnectionPool(
    conninfo=database_url,
    min_size=0,
    max_size=3,
    kwargs={"prepare_threshold": None},
)
```

**Why It Works / Gotchas:**
- **Zero PostgREST exposure:** Revoking privileges from `PUBLIC`, `anon`, and `authenticated` on the custom schema keeps internal backend tables invisible to Supabase's auto-generated REST layer and clears Supabase Security Linter warnings (`0` warnings verified).
- **Explicit `schema.table` SQL over session `search_path`:** Under PgBouncer transaction pooling (`port 6543`), connections are multiplexed across requests, so session-level `SET search_path` state is unreliable; prefixing every query with `screen_to_sop.<table>` eliminates cross-app table ambiguity.
- **Disabling prepared statements (`prepare_threshold=None`):** `psycopg3` auto-prepares repeated queries by default, which breaks when PgBouncer routes consecutive statements to different backend server connections. Setting `min_size=0, max_size=3` also bounds idle connections on small instances (`40/40` `pytest` tests passing against live Shared Supabase).

**References:**
- [psycopg3 Prepared Statements & PgBouncer](https://www.psycopg.org/psycopg3/docs/advanced/prepare.html)
- [Supabase Connection Pooling Docs](https://supabase.com/docs/guides/database/connecting-to-postgres#connection-pooler)
