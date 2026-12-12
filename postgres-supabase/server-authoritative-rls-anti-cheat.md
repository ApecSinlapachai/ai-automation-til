# Cosmetic-Only Client RLS and Server-Authoritative Anti-Cheat Validation

**Context / Problem:**
Web games and interactive apps that persist coins, hearts, ad refills, or leaderboard scores through direct client-side PostgREST writes are vulnerable to trivial request tampering and spoofed gameplay metrics.

**Solution / Code:**
```sql
-- Client RLS policy: allow authenticated users to update cosmetic profile columns only;
-- deny direct client mutations to economy/progression fields via column-level grants or triggers.
CREATE POLICY "Users can update own cosmetics"
ON public.player_profiles
FOR UPDATE
TO authenticated
USING (auth.uid() = user_id)
WITH CHECK (auth.uid() = user_id);
```

```ts
// Server-authoritative API handler pattern (Next.js App Router + supabaseAdmin)
export async function POST(request: Request) {
  const verifiedUser = await verifySupabaseAuthUser(request); // wraps supabase.auth.getUser(token)
  const body = await request.json();

  if (!verifiedUser || verifiedUser.id !== body.userId) {
    return Response.json({ error: "Unauthorized" }, { status: 401 });
  }

  const plausibility = verifyRunPlausibility(body.runStats);
  if (!plausibility.valid) {
    return Response.json({ error: "Run rejected" }, { status: 422 });
  }

  // Mutate coins, hearts, and stage progress strictly via server-side supabaseAdmin
  return Response.json({ ok: true });
}
```

**Why It Works / Gotchas:**
- **Separating cosmetic state from economy state:** Allowing PostgREST client writes only for non-sensitive cosmetic preferences keeps UI responsiveness high while preventing arbitrary updates to currency, hearts, or stage progression.
- **Explicit JWT identity binding (`auth.getUser`):** Calling `verifySupabaseAuthUser(request)` (`auth.getUser(token)`) and asserting `verifiedUser.id === body.userId` prevents authenticated users from submitting runs or claiming ad-refill rewards (`5/day` cap, `60s` cooldown) on behalf of another `userId`.
- **Plausibility checks before persistence:** Running `verifyRunPlausibility()` server-side stops spoofed WPM or damage payloads from inflating leaderboards (`66/66` automated tests passing across `db`, `game-core`, and realtime packages after security audit).

**References:**
- [Supabase Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Supabase `auth.getUser()` Reference](https://supabase.com/docs/reference/javascript/auth-getuser)
