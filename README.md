# Today I Learned (TIL) — Atomic AI & Automation Engineering Notes

![TIL Entries](https://img.shields.io/badge/TIL%20Entries-37-blue)
![Language](https://img.shields.io/badge/Language-100%25%20English-brightgreen)
![Guardrails](https://img.shields.io/badge/PDPA%20%26%20Secret%20Guard-Automated-brightgreen)
![Focus](https://img.shields.io/badge/Focus-AI%20Agents%20%7C%20Full--Stack%20%7C%20Automation-orange)

Concise, production-tested engineering notes by **Sinlapachai Kaeobunrueang (Apec)** — *AI & AI Automation Engineer*.  
Every entry follows a strict **1 problem = 1 file (`< 1 screen`)** atomic format covering root causes, reproducible code, and production edge cases.

> **Flagship Repositories & Connect:**
> - **Unified 3-Flagship Portfolio Hub:** [apec-ai-portfolio.vercel.app](https://apec-ai-portfolio.vercel.app/) ([Repo](https://github.com/ApecSinlapachai/apec-ai-portfolio))
> - **Flagship #1 (Hybrid RAG):** [enterprise-rag-ops-copilot](https://github.com/ApecSinlapachai/enterprise-rag-ops-copilot) *(47/47 Pytest · 25/25 Golden Eval)*
> - **Flagship #2 (AI Agent Ops):** [production-ai-agent-ops](https://github.com/ApecSinlapachai/production-ai-agent-ops) *(40/40 Pytest · 0.00 PDPA Leak · 62.78% Cost Cut)*
> - **Flagship #3 (Screen-to-SOP):** [screen-to-sop-automation](https://github.com/ApecSinlapachai/screen-to-sop-automation) *(40/40 Pytest · 12/12 Golden Eval · 0.00% Secret Leak)*
> - **Deterministic Automation:** [fast-lead-automation](https://github.com/ApecSinlapachai/fast-lead-automation) *(Apps Script, LINE Flex API, n8n v2.0 — 85/85 Automated Tests)*
> - **Media Automation:** [agentic-media-pipeline](https://github.com/ApecSinlapachai/agentic-media-pipeline) *(Zero-dep Python + FFmpeg Audio/Video Automation)*
> - **GitHub:** [github.com/ApecSinlapachai](https://github.com/ApecSinlapachai) · **LinkedIn:** [linkedin.com/in/apec-sinlapachai](https://www.linkedin.com/in/apec-sinlapachai)

---

## Automated Publishing & Hygiene Pipeline

This public repository is exported from a private knowledge vault through a deterministic PowerShell pipeline (`sync_til_public.ps1` v2.0) that enforces strict separation between engineering TILs and private drafts:

```mermaid
flowchart LR
    A[Private Knowledge Vault] --> B{Status == public?}
    B -->|internal / draft| X[Excluded]
    B -->|public| C[Strip YAML & Wikilinks]
    C --> D[PDPA, Secret, Hygiene & EN Guard]
    D -->|Leak or Non-EN| Y[Abort Sync]
    D -->|0 Violations| E[README Index & Badge Parity Check]
    E --> F[Public GitHub: ai-automation-til]
```

---

## Tech Domains (37 Atomic Notes)

### 1. LLM Agents & Context Engineering (`llm-agents/`)
- [Tiered Gemini Model Routing and Deterministic 429 Fallbacks](./llm-agents/tiered-gemini-routing-and-429-fallback.md)
- [SQL-First LangGraph State Machine with Pre-LLM PDPA Redaction, HITL, and DLQ](./llm-agents/langgraph-sql-state-machine-pdpa-redaction-hitl-dlq.md)
- [Client-Side Canvas Pixel-Diff Keyframe Extraction for Multimodal Pipelines](./llm-agents/client-side-canvas-keyframe-extraction-multimodal.md)
- [Two-Tier Context Bridge and Deterministic QA for Multi-Agent Knowledge Bases](./llm-agents/two-tier-context-bridge-and-deterministic-qa.md)
- [Fine-Tuning vs. RAG vs. Context Engineering: Production Selection Matrix](./llm-agents/fine-tuning-vs-rag-vs-context-engineering.md)
- [Proxy-Aware Loopback PIN Auth and Zero-Lock-In 3-Channel Multimodal Extraction](./llm-agents/proxy-aware-loopback-pin-gateway-and-zero-lockin-multimodal-extraction.md)
- [Ticket-Sliced MCP E2E Loops, Pure Lobby-Scaling Modules, and Strict Tie-Only Roulettes](./llm-agents/ticket-sliced-mcp-e2e-loop-and-pure-scaling-modules.md)

### 2. Next.js & Modern Web (`nextjs-web/`)
- [Next.js App Router Open Graph Shallow-Merge Gotcha](./nextjs-web/app-router-opengraph-shallow-merge-gotcha.md)
- [Markdown + Zod SSOT with Hydration-Safe Bilingual SSG](./nextjs-web/markdown-zod-ssot-hydration-safe-bilingual-ssg.md)
- [Fixing a 15,520px Mermaid SVG Void in Tailwind v4 with a Deterministic Flowchart Parser](./nextjs-web/tailwind-v4-mermaid-svg-void-fix.md)
- [FOUC-Free Dark Mode in Tailwind v4 Using `@custom-variant dark`](./nextjs-web/tailwind-v4-fouc-free-dark-mode.md)
- [Zero-Re-render Thai OpenType Rendering via Dual-Layer DOM Refs](./nextjs-web/thai-opentype-zero-rerender-dom-ref.md)
- [Next.js 16 `proxy.ts` + `getClaims()` Defense-in-Depth Admin Guard](./nextjs-web/nextjs16-proxy-getclaims-admin-guard.md)
- [Same-Origin Next.js SSE Proxy and Client Payload Budgeting Under Vercel's 4.5 MB Cap](./nextjs-web/same-origin-sse-proxy-and-vercel-4-5mb-budget.md)
- [Deterministic Missing-Field Evaluators and Native Dialog Focus Return in React 19](./nextjs-web/deterministic-missing-fields-and-a11y-dialog-focus-return.md)
- [Unified Multi-Demo Studio Shell: Pluggable Health Labels & Lifted WAI-ARIA Tabs](./nextjs-web/unified-multi-demo-studio-shell-and-lifted-aria-tabs.md)
- [Single-Owner HITL Staging Schema, XSS-Safe Expired JSON-LD, and Offline Satori Fonts](./nextjs-web/hitl-staging-schema-xss-safe-jsonld-and-offline-satori-fonts.md)

### 3. PostgreSQL & Supabase (`postgres-supabase/`)
- [Thai–English Hybrid Search with PostgreSQL `pgvector`, `pg_trgm`, and `PyThaiNLP`](./postgres-supabase/thai-english-hybrid-search-pgvector-pythainlp.md)
- [Sync `def` FastAPI Routes for `psycopg_pool` and Supabase `SET search_path = ''` Hardening](./postgres-supabase/fastapi-sync-psycopg3-and-supabase-search-path.md)
- [Schema Isolation (`screen_to_sop.*`) and PgBouncer Transaction Pooling on Shared Supabase](./postgres-supabase/shared-supabase-schema-isolation-pgbouncer.md)
- [Cosmetic-Only Client RLS with Server-Authoritative Anti-Cheat Validation](./postgres-supabase/server-authoritative-rls-anti-cheat.md)
- [Zero-`service_role` Supabase RLS (`anon` INSERT-Only) with `23505` Collision Retries](./postgres-supabase/zero-service-role-supabase-rls-insert-only.md)

### 4. Python Tooling & Guardrails (`python/`)
- [Static AST Verification and Secret/PDPA Guardrails for LLM-Generated Automation Code](./python/ast-verification-guardrails-for-llm-code.md)

### 5. Workflow Automation (`automation/`)
- [Multi-Platform n8n Router Built and Verified via Live MCP and Workflow SDK](./automation/n8n-multi-platform-router-mcp-and-sdk-testing.md)
- [Apps Script Thai Phone Normalization (`@` Text Format) and Dynamic LINE Flex Actions](./automation/apps-script-thai-phone-normalization-and-line-flex.md)
- [Hardening Google Apps Script with `LockService`, Formula-Injection Escaping, and Retry Keys](./automation/apps-script-lockservice-and-formula-injection-guard.md)
- [Google Docs API Bottom-to-Top `vMerge` Table Expansion and Atomic Sheets Locking](./automation/google-docs-vmerge-table-expansion-and-sheets-atomic-lock.md)
- [Timezone-Windowed B2B Jitter Scheduler, Auto-Stop Poller, and SQLite UTC Guard](./automation/b2b-outreach-timezone-jitter-scheduler-and-sqlite-utc-guard.md)
- [Playwright Live-DOM Visual QA Gate, Event-Loop Bridge, and Adaptive < 1 MB JPEG Export](./automation/playwright-live-dom-visual-qa-and-event-loop-safe-jpeg-export.md)
- [Fail-Closed Social Fact-Check Validator and Zero-Network Thai WOFF2 Embedding](./automation/fail-closed-social-fact-check-and-embedded-thai-woff2.md)

### 6. FFmpeg & Media Pipelines (`ffmpeg-media/`)
- [8x Faster HyperFrames Video Rendering on Windows via Software GPU Mode and Contact Sheet QA](./ffmpeg-media/hyperframes-windows-software-gpu-8x-speedup.md)
- [Zero-Dependency FFmpeg Silence Auto-Cut (`-50 dB`) and `-16 LUFS` Loudness Normalization](./ffmpeg-media/ffmpeg-loudnorm-16-lufs-silence-auto-cut.md)

### 7. DevOps & Security Operations (`devops-ops/`)
- [PowerShell Public TIL Export Pipeline with Automated Secret, PDPA, and Language Guardrails](./devops-ops/powershell-public-til-sanitizer-and-secret-guard.md)
- [Hybrid Git + Rojo + Studio MCP Workflow, Client-Applied Impulse, and CleanupScope in Luau](./devops-ops/roblox-hybrid-git-rojo-mcp-client-impulse-and-cleanup-scope.md)

### 8. Game Development & Interactive Engines (`game-dev/`)
- [Directional Pair Tag-Back Immunity and Spectate-Safe Camera Shake in Luau](./game-dev/directional-pair-tag-back-immunity-and-spectate-safe-camera-shake.md)
- [Pre-Warmed AudioPlayer Pool, Instance-Based PreloadAsync, and MCP Evidence-Gated Playtests in Luau](./game-dev/prewarmed-audio-pool-preloadasync-instances-and-mcp-evidence-gates.md)
- [Universal Round Standings Contract, Streaming Pre-Warm, and Top-Only Trampoline Checks in Luau](./game-dev/universal-round-standings-contract-and-streaming-prewarm.md)
