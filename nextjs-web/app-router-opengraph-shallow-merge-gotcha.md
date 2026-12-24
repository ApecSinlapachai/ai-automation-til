# Preventing Next.js App Router Child Layouts from Dropping og:image via Shallow Merge

**Context / Problem:**
When configuring a root `app/opengraph-image.tsx` (`1200×630` via `next/og` `ImageResponse`) and `metadataBase` in root `app/layout.tsx`, the homepage social preview renders as expected. However, overriding `openGraph` or `twitter` in a nested route's `layout.tsx` (such as `/demos/*`) to set a custom title or description causes Next.js App Router to shallow-merge metadata at the object level—silently dropping the parent `images` array and leaving blank preview cards on LinkedIn and X.

**Solution / Code:**
```typescript
// 1. Root app/layout.tsx must define metadataBase alongside app/opengraph-image.tsx (1200x630 ImageResponse)
// 2. Every child layout.tsx that overrides openGraph or twitter must explicitly re-declare images:
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Live AI Demo | App",
  description: "Interactive demo summary for social link previews.",
  openGraph: {
    type: "website",
    url: "https://example.com/demos/rag-copilot",
    title: "Live AI Demo | App",
    description: "Interactive demo summary for social link previews.",
    images: [{ url: "/opengraph-image", width: 1200, height: 630, alt: "Live AI Demo" }],
  },
  twitter: {
    card: "summary_large_image",
    title: "Live AI Demo | App",
    description: "Interactive demo summary for social link previews.",
    images: ["/opengraph-image"],
  },
};
```

**Why It Works / Gotchas:**
- **Shallow-merge behavior:** Next.js replaces the entire `openGraph` and `twitter` objects when a child segment defines them, rather than deep-merging nested `images` from parent layouts.
- **Relative path resolution:** Setting `metadataBase` in the root `app/layout.tsx` lets every child layout safely reference `"/opengraph-image"` without hardcoding deployment domains per card.
- **Verified outcome:** Explicitly declaring both `openGraph.images` and `twitter.images` across nested demo layouts generated `13/13` routes cleanly (including `/opengraph-image` and `/icon.svg`) with `0` ESLint/TypeScript errors.
