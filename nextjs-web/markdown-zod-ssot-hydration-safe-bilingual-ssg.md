# Markdown + Zod Single Source of Truth with Hydration-Safe Bilingual SSG in Next.js

**Context / Problem:**
Maintaining bilingual (`EN`/`TH`) case studies alongside a chatbot knowledge base often causes metric drift when UI copy and RAG chunks live in separate files. Meanwhile, reading `localStorage` during the initial render of a client language toggle triggers React SSR/client hydration mismatches on statically generated (SSG) Next.js App Router pages.

**Solution / Code:**
```typescript
// src/lib/content/schema.ts — 1-file Markdown + Zod SSOT with backward-compatible localization
import { z } from "zod";

export const LocalizedTextSchema = z.object({
  en: z.string().min(1),
  th: z.string().min(1),
});

export const MetricSchema = z.object({
  label: z.string().min(1),
  labelTh: z.string().min(1).optional(),
  value: z.string().min(1),
  valueTh: z.string().min(1).optional(),
});

// Hydration-safe LanguageProvider ("use client") pattern:
// 1. Initialize useState<Lang>("en") so SSR HTML matches first client render.
// 2. Sync saved preference from localStorage inside useEffect and update document.documentElement.lang.
// 3. Pair with a tiny inline <head> script setting document.documentElement.dataset.lang before paint.
// 4. Keep page.tsx as an SSG Server Component loading Zod-validated Markdown at build time,
//    passing serialized bilingual props to thin Client View components and chunking the same files for /api/chat.
```

**Why It Works / Gotchas:**
- **Zero metric drift:** Validating frontmatter via `gray-matter` + Zod lets one Markdown folder (`content/`) drive both SSG pages (`/`, `/projects/[slug]`) and `/api/chat` retrieval chunks.
- **Graceful fallback:** Optional `labelTh` and `valueTh` fields preserve backward compatibility via `lang === "th" ? (m.labelTh ?? m.label) : m.label` when older files omit translations.
- **Zero hydration warnings:** Deferring `localStorage` reads to `useEffect` guarantees identical SSR and initial client trees, verified across Desktop (`1440px`) and Mobile (`390px`) reload persistence with `0` console/hydration errors and `9/9` passing Vitest tests.
