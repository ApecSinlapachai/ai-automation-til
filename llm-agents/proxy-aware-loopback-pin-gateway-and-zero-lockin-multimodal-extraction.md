# Proxy-Aware Loopback PIN Auth and Zero-Lock-In 3-Channel Multimodal Extraction

**Context / Problem:**
When serving a local-first FastAPI + React SPA over a reverse proxy (such as `tailscale serve`) for mobile access, `request.client.host` resolves to `127.0.0.1`—causing naive localhost auth exemptions to silently bypass PIN protection for remote traffic and collapsing IP rate-limiting into one shared bucket. At the same time, coupling multimodal extraction exclusively to a cloud LLM API risks hard workflow stalls on `429` quota exhaustion or unconfigured API keys.

**Solution / Code:**
```python
from urllib.parse import urlsplit
from fastapi import Request

PROXY_INDICATOR_HEADERS = (
    "x-forwarded-for", "x-real-ip", "forwarded",
    "x-forwarded-host", "x-forwarded-proto", "via", "tailscale-user-login",
)
LOOPBACK_HOSTS = frozenset({"127.0.0.1", "::1", "testclient"})

def is_direct_local_request(request: Request) -> bool:
    """Allow localhost PIN bypass ONLY for direct, non-proxied loopback requests."""
    peer = request.client.host.strip() if request.client and request.client.host else ""
    if peer not in LOOPBACK_HOSTS:
        return False
    if any(request.headers.get(h) for h in PROXY_INDICATOR_HEADERS):
        return False
    host = (urlsplit(f"//{request.headers.get('host', '')}").hostname or "").lower()
    allowed = {"localhost", "127.0.0.1", "::1"} | ({"testserver"} if peer == "testclient" else set())
    return host in allowed

def client_lockout_bucket(request: Request) -> str:
    """Isolate brute-force lockout buckets per forwarded mobile IP behind a loopback proxy."""
    peer = request.client.host.strip() if request.client and request.client.host else "__unknown__"
    if peer in LOOPBACK_HOSTS:
        fwd = (request.headers.get("x-forwarded-for") or "").split(",")[0].strip()
        if fwd:
            return f"{peer}:{fwd}"
    return peer
```

**Why It Works / Gotchas:**
- **Reverse-Proxy Auth Trap:** Inspecting both `request.client.host` and proxy headers (`X-Forwarded-*`, `Tailscale-User-Login`) plus a strict `Host` allowlist prevents remote tunnel traffic from inheriting localhost exemptions, while `peer:forwarded_ip` keys isolate brute-force lockouts per mobile client. Pair with constant-time HMAC-SHA256 `HttpOnly` `SameSite=Lax` cookies (`Secure` when HTTPS or `X-Forwarded-Proto: https`) and native `<dialog>.showModal()` masking until unlocked.
- **3-Channel Zero-Lock-In Extraction:** Binding one canonical Pydantic v2 schema to three input paths—(1) direct multimodal API (`gemini-2.5-flash` with magic-byte JPEG/PNG/WebP/GIF/HEIC validation and clean `503`/`429`/`408` degradation), (2) IDE agent skill pushing to `POST /drafts`, and (3) mobile LLM skill + JSON schema paste—keeps operations running at `$0` API cost without vendor lock-in.
- **Deterministic Post-Processing:** Strip PII (phones, daily rates) from directory context before prompt injection, match names on strict token boundaries, and emit conflict warnings instead of silently overwriting OCR'd license numbers. Verified with `48/48` pytest passing in `1.98s` and `0` frontend lint/build errors.
