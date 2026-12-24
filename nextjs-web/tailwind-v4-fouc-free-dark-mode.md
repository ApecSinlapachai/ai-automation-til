# FOUC-Free Class-Based Dark Mode in Tailwind CSS v4 with Next.js App Router

**Context / Problem:**
In Tailwind CSS v4, `dark:` utilities default to `@media (prefers-color-scheme: dark)` rather than a `.dark` class selector. Meanwhile, reading `localStorage` inside a React `useEffect` toggle alone causes a visible Flash of Unstyled/Wrong-Theme Content (FOUC) before hydration completes on Next.js App Router pages.

**Solution / Code:**
```css
/* globals.css — Enable class-based .dark variant in Tailwind CSS v4 */
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

```tsx
// app/layout.tsx — Synchronous <head> script applies .dark before first paint
const themeInitScript = `
  try {
    const saved = localStorage.getItem("app-theme");
    const prefersDark = window.matchMedia("(prefers-color-scheme: dark)").matches;
    if (saved === "dark" || (!saved && prefersDark)) {
      document.documentElement.classList.add("dark");
    }
  } catch {}
`;

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <head>
        <script dangerouslySetInnerHTML={{ __html: themeInitScript }} />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

**Why It Works / Gotchas:**
- **Explicit v4 variant:** `@custom-variant dark (&:where(.dark, .dark *));` restores deterministic `.dark` class toggling in Tailwind CSS v4 without a legacy `tailwind.config.js` file.
- **Pre-paint execution:** Placing the tiny synchronous script inside `<head>` ensures `document.documentElement.classList` is updated before the browser paints the initial frame, eliminating Light-to-Dark flicker on reload.
- **Hydration safety:** Pair `suppressHydrationWarning` on `<html>` (required because the inline script mutates `class` before React hydrates) with client state sync in `ThemeToggle.tsx`; verified in live browser QA across `1440×900` Light/Dark modes and `375×812` mobile with `0` console errors.
