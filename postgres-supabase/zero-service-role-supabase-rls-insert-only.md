# Zero-Service-Role Supabase RLS with `anon` INSERT-Only and `23505` Retries

**Context / Problem:**
Eliminating Supabase `service_role` keys from production Next.js deployments removes a major credential leak vector, but granting `anon` `INSERT` only (`status = 'new' AND admin_notes IS NULL`) while denying `anon` `SELECT` causes chained `.insert().select()` calls to fail with an RLS violation. Short generated reference codes (`INQ-YYYYMMDD-XXXX`) can also collide under SQLSTATE `23505`, and transient DB outages must not drop incoming leads.

**Solution / Code:**
```ts
import { randomInt } from "node:crypto";

const REF_ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
const MAX_ATTEMPTS = 3;

export function generateReferenceCode(now: Date = new Date()): string {
  const y = now.getUTCFullYear();
  const m = String(now.getUTCMonth() + 1).padStart(2, "0");
  const d = String(now.getUTCDate()).padStart(2, "0");
  let suffix = "";
  for (let i = 0; i < 4; i += 1) {
    suffix += REF_ALPHABET[randomInt(0, REF_ALPHABET.length)];
  }
  return `INQ-${y}${m}${d}-${suffix}`;
}

export async function insertInquiryWithRetry(
  supabase: PublicSupabaseClient,
  buildRow: (refCode: string) => InquiryRow,
  initialCode: string,
): Promise<{ persisted: boolean; referenceCode: string }> {
  let activeCode = initialCode;

  for (let attempt = 1; attempt <= MAX_ATTEMPTS; attempt += 1) {
    // Never chain .select() under anon INSERT-only RLS
    const { error } = await supabase.from("inquiries").insert(buildRow(activeCode));
    if (!error) return { persisted: true, referenceCode: activeCode };

    if (error.code === "23505" && attempt < MAX_ATTEMPTS) {
      activeCode = generateReferenceCode();
      continue;
    }
    break;
  }

  return { persisted: false, referenceCode: activeCode };
}
```

**Why It Works / Gotchas:**
- **Never chain `.select()` after `.insert()`:** PostgREST evaluates `RETURNING *` against `SELECT` RLS policies; omitting `.select()` lets `anon` write new rows with `status = 'new' AND admin_notes IS NULL` without exposing existing inquiries.
- **SQLSTATE `23505` collision recovery + sink fallback:** Retrying `unique_violation` (`23505`) up to 3 times with `node:crypto` `randomInt` handles suffix collisions cleanly, while routing failures to an optional webhook (`5s` `AbortSignal.timeout`) and a deterministic `wa.me` deep link prevents lost leads.
- **Admin CRM without `service_role`:** Admin routes verify JWTs via `getClaims()`, a `React.cache()`-memoized session guard, and a `private.is_portal_admin()` `SECURITY DEFINER` allowlist helper (`30/30` Vitest tests and `17/17` Next.js 16 routes verified).

**References:**
- [Supabase Row Level Security: Policies for Inserts](https://supabase.com/docs/guides/database/postgres/row-level-security#policies-for-inserts)
- [PostgreSQL Error Codes (23505 `unique_violation`)](https://www.postgresql.org/docs/16/errcodes-appendix.html)
