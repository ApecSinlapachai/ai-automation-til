# Zero-Re-render Thai OpenType DOM-Ref Rendering for Browser Typing Engines

**Context / Problem:**
Wrapping individual Unicode codepoints in `<span>` tags to color typed characters breaks Thai OpenType grapheme shaping—detaching combining vowels and shifting tone marks out of alignment. Additionally, triggering React tree re-renders on every keystroke introduces frame drops and visual jitter during fast typing.

**Solution / Code:**
```typescript
// Dual-layer intact NFC word DOM refs (0 React re-renders on the keystroke hot loop)
export interface WordDomRefs {
  wrapperEl: HTMLSpanElement;
  baseEl: HTMLSpanElement;       // Layer 1: Full unbroken NFC word string (never split per char)
  typedEl: HTMLSpanElement;      // Layer 2: Absolute overlay updated via typedEl.textContent = typedPrefix
  errorSpacerEl: HTMLSpanElement;
  errorTailEl: HTMLSpanElement;  // Layer 3: Combining-mark safe error tail (e.g. '◌่◌่◌่' for standalone marks)
  errorBadgeEl: HTMLSpanElement; // DOM-ref '⌫ N' counter pill
}

// Companion CSS invariant for Thai OpenType mark positioning (e.g. vowels ิ/ี/ุ/ู, tones ่/้/๊/๋):
// font-feature-settings: "kern" 1, "liga" 1;
// letter-spacing: 0 !important;
```

**Why It Works / Gotchas:**
- **Intact OpenType shaping:** Keeping Layer 1 (`baseEl`) as a single unbroken NFC-normalized string and overlaying Layer 2 (`typedEl`) directly lets the browser shaping engine position combining vowels and tone marks accurately.
- **Zero-re-render hot loop:** Mutating `textContent` through `WordDomRefs` bypasses React reconciliation on valid keystrokes; React/Zustand only re-render on word completion, error, combo change, layout banner toggle, or `250ms` metrics ticks.
- **Standalone combining-mark errors:** Prefixing stray combining marks with a dotted-circle placeholder (`◌`) in `errorTailEl` alongside an inline backspace counter (`⌫ N`) prevents invisible or overlapping error feedback, verified across `66/66` automated tests and local production E2E with `0` console errors.
