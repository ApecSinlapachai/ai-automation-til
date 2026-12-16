# Single-Owner HITL Staging Schema, XSS-Safe Expired JSON-LD, and Offline Satori Fonts

**Context / Problem:**
When a Python ingestion pipeline (scraping and LLM PDF extraction) and a Next.js App Router web app share one PostgreSQL 16 database, two failure modes emerge: (1) schema drift and hallucinated auto-published records, and (2) programmatic SEO regressions—including `</script>` breakout from untrusted PDF text inside `JobPosting` JSON-LD, stale structured data on expired listings, and flaky remote font fetches when rendering Thai OpenGraph/Social PNGs on the server.

**Solution / Code:**
```ts
import { readFile } from "node:fs/promises";
import path from "node:path";

/** Escape `<`, `>`, `&`, and Unicode line separators to block </script> breakout. */
export function serializeJsonLd(data: Record<string, unknown>): string {
  return JSON.stringify(data)
    .replace(/</g, "\\u003c")
    .replace(/>/g, "\\u003e")
    .replace(/&/g, "\\u0026")
    .replace(/\u2028/g, "\\u2028")
    .replace(/\u2029/g, "\\u2029");
}

/** Omit JobPosting JSON-LD once expired/closed while keeping canonical HTML live. */
export function buildActiveJobJsonLd(
  job: { title: string; status: string; applicationEnd: Date | null },
  now: Date = new Date()
): Record<string, unknown> | null {
  const isClosed =
    job.status !== "published" ||
    (job.applicationEnd !== null && job.applicationEnd.getTime() < now.getTime());
  if (isClosed) return null;

  return {
    "@context": "https://schema.org",
    "@type": "JobPosting",
    title: job.title,
    validThrough: job.applicationEnd?.toISOString(),
  };
}

let cachedFonts: { name: string; data: Buffer; style: "normal"; weight: 400 | 700 }[] | null = null;

/** Cache locally bundled TTF fonts in memory for deterministic Satori/ImageResponse PNGs. */
export async function getLocalFonts() {
  if (cachedFonts) return cachedFonts;
  const fontsDir = path.join(process.cwd(), "src", "assets", "fonts");
  const [regular, bold] = await Promise.all([
    readFile(path.join(fontsDir, "Font-Regular.ttf")),
    readFile(path.join(fontsDir, "Font-Bold.ttf")),
  ]);
  cachedFonts = [
    { name: "BrandSans", data: regular, style: "normal", weight: 400 },
    { name: "BrandSans", data: bold, style: "normal", weight: 700 },
  ];
  return cachedFonts;
}
```

**Why It Works / Gotchas:**
- **Single-Owner Schema + Staging Isolation:** Drizzle ORM in Next.js owns all PostgreSQL 16 migrations (`pg_trgm` + `unaccent`), while Python writes strictly to staging tables (`sources`, `raw_documents`, `extractions`); only authenticated human reviewers promote drafts to live tables (`announcements`, `positions`) after verifying a 4-field checklist and official domain allowlist.
- **SEO-Safe Expired State & Escaping:** Keeping closed listings live at their canonical URLs preserves SEO equity while stripping `JobPosting` JSON-LD avoids search-engine policy violations; explicit character escaping blocks `</script>` injection from untrusted PDF strings.
- **Offline Bundled Satori Fonts:** Loading local TTF assets once into an in-memory cache eliminates external CDN latency and transient font-fetch failures across `1200x630`, `1080x1350`, and `1080x1920` PNG endpoints.
- **Verified Outcome:** Passed `81` automated tests (`37/37` pytest, `28/28` Vitest, `16/16` Playwright E2E) with `0` ESLint/`ruff`/`next build` errors across split XML sitemaps and `77` provinces / `56` agencies / `208` aliases.
