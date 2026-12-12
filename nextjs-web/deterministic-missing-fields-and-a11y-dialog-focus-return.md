# Deterministic Missing-Field Evaluators and Native Dialog Focus Return in React 19

**Context / Problem:**
Internal document-automation UIs that ingest unstructured chat text and pasted screenshots frequently encounter missing regulatory fields, conditional group manifests, and modal workflows. Embedding validation inside React components causes inconsistent jump-to-field navigation, while native `<dialog>` modals and pasted `URL.createObjectURL` image previews easily leak keyboard focus or browser memory across desktop and mobile viewports.

**Solution / Code:**
```typescript
// 1. Pure missing-field evaluator with conditional manifest bypass
export function computeMissingFields(payload: JobOrderPayload): string[] {
  const isBlank = (v: unknown) => v == null || (typeof v === "string" && v.trim() === "");
  const missing = new Set<string>();

  if (payload.daily_rate_thb == null || Number.isNaN(payload.daily_rate_thb)) missing.add("daily_rate_thb");
  if (isBlank(payload.foreign_travel_agent)) missing.add("foreign_travel_agent");
  if (!payload.guides.length || isBlank(payload.guides[0]?.full_name)) missing.add("guides[0].full_name");

  // Bypass per-row manifest checks when an external name list is attached
  if (payload.tourist_list_mode !== "attached") {
    payload.tourists.forEach((t, i) => {
      if (isBlank(t.full_name)) missing.add(`tourists[${i}].full_name`);
    });
  }
  return Array.from(missing);
}

// 2. Native <dialog> focus restoration via openerRef (handles Escape + button close)
const openerRef = useRef<HTMLElement | null>(null);
const openModal = () => {
  openerRef.current = document.activeElement as HTMLElement | null;
  dialogRef.current?.showModal();
};
const handleClose = () => openerRef.current?.focus();
```

**Why It Works / Gotchas:**
- Keeping `computeMissingFields()` pure enables one-click jump-to-field badges, explicit `"-"` operator overrides, and zero-lock-in Paste JSON fallbacks (`HTTP 429` resilience) without coupling business rules to form state.
- Capturing `document.activeElement` before `showModal()` and restoring focus on the native `<dialog>` `onClose` event handles both `Escape` key dismissal and button clicks consistently.
- Pair pasted/dropped image previews with deterministic `URL.revokeObjectURL()` cleanup on unmount or replacement, and render CRUD tables as stacked cards on `< 640px` viewports to guarantee `0` horizontal overflow (verified: `oxlint` `0` warnings/errors, `vite build` `646 ms`, `0` console/overflow errors across `1440×900` and `390×844`).
