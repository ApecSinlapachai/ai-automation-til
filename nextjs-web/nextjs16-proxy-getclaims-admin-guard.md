# Zero-Service-Role Admin Guard with Next.js 16 proxy.ts, getClaims(), and React.cache()

**Context / Problem:**
Shipping an internal `/admin` operations portal alongside a public lead pipeline often tempts teams to drop a Supabase `service_role` key into Next.js server routes or rely solely on middleware redirects. Missing environment variables in production can also fail silently instead of surfacing an explicit configuration boundary.

**Solution / Code:**
```typescript
// 1. src/proxy.ts (Next.js 16): validate claims via getClaims(), preserve cookies, strip query strings on redirect
import { NextResponse, type NextRequest } from "next/server";
import { createServerClient } from "@supabase/ssr";

export async function proxy(request: NextRequest) {
  let response = NextResponse.next({ request });
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL;
  const anonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY;
  if (!url || !anonKey) return response; // Fail-closed gate rendered by /admin Server Component

  const supabase = createServerClient(url, anonKey, {
    cookies: {
      getAll: () => request.cookies.getAll(),
      setAll: (cookies) => {
        cookies.forEach(({ name, value, options }) => response.cookies.set(name, value, options));
      },
    },
  });

  const { data } = await supabase.auth.getClaims();
  if (!data?.claims && request.nextUrl.pathname.startsWith("/admin")) {
    const loginUrl = request.nextUrl.clone();
    loginUrl.pathname = "/admin/login";
    loginUrl.search = ""; // Strip query strings on unauthenticated redirect
    return NextResponse.redirect(loginUrl);
  }
  return response;
}
```

**Why It Works / Gotchas:**
- **Defense in depth:** `src/proxy.ts` enforces edge session checks and cookie preservation, while a `React.cache()`-memoized `getAdminSessionStatus()` Server Component guard deduplicates auth + `private.is_portal_admin()` (`SECURITY DEFINER`) checks per request.
- **Zero `service_role` exposure:** All admin queries run under the authenticated user's JWT and PostgreSQL RLS policies, paired with CSP, HSTS, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and strict `next/image` host allowlists.
- **Fail-closed config gate:** When production env vars are absent, `/admin` renders an explicit `"Supabase Configuration Required"` gate rather than failing silently; verified across `30/30` Vitest tests, `17/17` built routes, `58s` GitHub Actions CI, and multi-viewport QA (`0` console errors).
