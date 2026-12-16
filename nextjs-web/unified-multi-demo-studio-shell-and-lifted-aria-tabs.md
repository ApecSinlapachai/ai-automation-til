# Unified Multi-Demo Studio Shell: Pluggable Health Labels & Lifted WAI-ARIA Tabs

**Context / Problem:**
When onboarding a stateless multimodal SSE workbench into a Next.js 15 App Router hub alongside two PostgreSQL-backed demos, the new route drifted from the shared shell: it nested a duplicate `<main>` landmark inside the root layout, showed an inaccurate `ONLINE • PG16 CONNECTED` status from the shared health banner, kept redundant inner pill toggles instead of top-level WAI-ARIA tabs, and omitted canonical/OpenGraph metadata.

**Solution / Code:**
```tsx
// 1. Pluggable readyLabel in shared DemoHealthBanner (no hardcoded DB assumption)
interface DemoHealthBannerProps {
  status: "checking" | "warming" | "ready" | "degraded" | "offline";
  readyLabel?: string; // Override default DB-connected label for stateless SSE APIs
  endpoint: string;    // Always pass same-origin proxy prefix (e.g. "/api/proxy/sop")
  accent: "indigo" | "cyan" | "violet";
  onRetry: () => void;
}

// 2. Lift mode switching into page-level DemoTabBar while preserving child capture state
const tabsId = useId();
const [activeTab, setActiveTab] = useState<"samples" | "capture">("samples");
const [extractedKeyframeCount, setExtractedKeyframeCount] = useState(0);

<DemoTabBar
  tabs={[
    { id: "samples", label: t.tabSamples, icon: <Sparkles className="h-4 w-4 shrink-0" /> },
    { id: "capture", label: t.tabCapture, icon: <Video className="h-4 w-4 shrink-0" />, badge: extractedKeyframeCount, badgeTone: "violet" },
  ]}
  activeTab={activeTab}
  onChange={setActiveTab}
  accent="violet"
  idPrefix={tabsId}
/>
```

**Why It Works / Gotchas:**
- **No implicit backend assumptions in shared UI:** Making `readyLabel` optional (`ONLINE • PG16 CONNECTED` default, `ONLINE • SSE STREAMING READY` override) prevents factual status mismatches across heterogeneous backends while keeping one health banner component.
- **State preservation across lifted tabs:** Moving the `samples`/`capture` switcher to the page-level `DemoTabBar` removes redundant inner pills and unifies keyboard navigation (`useId()` ARIA linkage, `focus-visible` rings, `aria-live="polite"` stepper), while keeping `CapturePanel` mounted preserves extracted `<canvas>` keyframes across tab switches.
- **Shell Conformance Pass:** Replacing the nested `<main>` with a standard container `<div>` and aligning `layout.tsx` canonical + `opengraph-image` metadata passed `eslint`, `tsc --noEmit`, `43/43` Vitest, and `17/17` Next.js production routes cleanly.
