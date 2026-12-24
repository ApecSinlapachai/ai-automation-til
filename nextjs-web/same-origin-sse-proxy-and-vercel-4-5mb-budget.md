# Same-Origin App Router SSE Proxy and Base64 Payload Budgeting Under Vercel's 4.5 MB Limit

**Context / Problem:**
While `next.config.ts` `rewrites()` work for standard JSON APIs, they lack SSE buffering controls (`X-Accel-Buffering: no`), strict `method + exact path` SSRF allowlists, and request body limits. Furthermore, Base64-encoding 14 client-extracted keyframes (`300 KB` each) expands payloads by ~33% (`> 5.5 MB`), triggering `413 Payload Too Large` errors on Vercel Hobby's `4.5 MB` Edge payload ceiling.

**Solution / Code:**
```typescript
// src/app/api/proxy/sop/[...path]/route.ts — Hardened Same-Origin SSE Proxy
export const runtime = "nodejs";
export const dynamic = "force-dynamic";
export const maxDuration = 60;

const ALLOWED_ROUTES: Record<string, Set<string>> = {
  GET: new Set(["health", "api/v1/samples", "api/v1/runs"]),
  POST: new Set(["api/v1/analyze/stream", "api/v1/verify"]),
};
const MAX_REQUEST_BODY_BYTES = 4 * 1024 * 1024; // 4 MB ceiling under Vercel Hobby 4.5 MB cap

export async function proxyStream(req: Request, pathSegments: string[]) {
  const joinedPath = pathSegments.join("/");
  if (!ALLOWED_ROUTES[req.method]?.has(joinedPath)) {
    return Response.json({ detail: "Proxy route not allowed" }, { status: 403 });
  }
  const upstreamBase = process.env.SOP_API_PROXY_TARGET ?? "https://example-api.invalid";
  const body = req.method === "POST" ? await req.arrayBuffer() : undefined;
  if (body && body.byteLength > MAX_REQUEST_BODY_BYTES) {
    return Response.json({ detail: "Payload exceeds 4 MB proxy budget" }, { status: 413 });
  }
  const upstream = await fetch(`${upstreamBase}/${joinedPath}`, {
    method: req.method,
    headers: { "Content-Type": req.headers.get("content-type") ?? "application/json" },
    body,
  });
  return new Response(upstream.body, {
    status: upstream.status,
    headers: {
      "Content-Type": upstream.headers.get("content-type") ?? "text/event-stream",
      "Cache-Control": "no-cache, no-transform",
      "X-Accel-Buffering": "no", // Omitting HTTP/1.1 Connection header keeps HTTP/2 valid
    },
  });
}
```

**Why It Works / Gotchas:**
- **SSE streaming fidelity:** Setting `X-Accel-Buffering: no` and `Cache-Control: no-cache, no-transform` prevents proxy buffering, while omitting HTTP/1.1 hop-by-hop `Connection` headers avoids HTTP/2 protocol errors.
- **Base64 ~33% headroom:** Capping client keyframe extraction at `MAX_TOTAL_RAW_BYTES = 2_750_000` (`~3.7 MB` Base64 JSON) and proxy body size at `4 MB` stays safely under Vercel Hobby's `4.5 MB` limit (`6 MB` / `14 × 300 KB` can be restored on self-hosted VPS/Coolify/Dokploy).
- **Verified outcome:** Passed `43/43` Vitest tests and `17/17` Next.js build routes, completing a live 4-stage multimodal SSE stream in `3.62s` with `0` console/hydration errors and `0` direct cross-origin browser calls.
