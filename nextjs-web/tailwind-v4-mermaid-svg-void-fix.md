# Replacing a 15,520px Mermaid v11 SVG Void in Tailwind v4 with a Deterministic Flowchart Parser

**Context / Problem:**
Under Next.js 15 + Tailwind CSS v4, runtime `mermaid@11.4.1` (`dagre`) inflated SVG node bounding boxes (`~2,089` SVG units between nodes), producing a `2140 × 15520 px` SVG `viewBox` (`4,378 px` tall card) with microscopic `~63 × 17 px` labels even with `htmlLabels: false`. Additionally, `<ReactMarkdown>` rendered a duplicate raw ` ```mermaid ` fence beneath the diagram card, and wide 7-column tables overflowed narrow grid columns.

**Solution / Code:**
```typescript
interface ParsedNode {
  id: string;
  kind: "start" | "step" | "end";
  stepNumber?: string;
  actionType?: string;
  label: string;
  hasEnv: boolean;
}

export function parseMermaidFlowchart(chart: string): ParsedNode[] {
  const nodes: ParsedNode[] = [];
  const seenIds = new Set<string>();

  for (const rawLine of chart.split("\n")) {
    const line = rawLine.trim();
    if (!line || line.startsWith("flowchart") || line.includes("-->")) continue;

    const terminalMatch = line.match(/^([A-Za-z0-9_]+)\(\["(.+?)"\]\)$/);
    if (terminalMatch) {
      const [, id, rawLabel] = terminalMatch;
      if (seenIds.has(id)) continue;
      seenIds.add(id);
      nodes.push({ id, kind: id.toLowerCase() === "start" ? "start" : "end", label: rawLabel.trim(), hasEnv: false });
      continue;
    }

    const stepMatch = line.match(/^([A-Za-z0-9_]+)\["(.+?)"\]$/);
    if (stepMatch) {
      const [, id, rawLabel] = stepMatch;
      if (seenIds.has(id)) continue;
      seenIds.add(id);
      const hasEnv = /\s*(?:\(ENV\)|\[ENV\])\s*$/i.test(rawLabel);
      let label = rawLabel.replace(/\s*(?:\(ENV\)|\[ENV\])\s*$/i, "").trim();
      const numMatch = label.match(/^(\d+)\.\s*(.+)$/);
      if (numMatch) label = numMatch[2].trim();
      const actionMatch = label.match(/^([A-Z_]+):\s*(.+)$/);
      if (actionMatch) label = actionMatch[2].trim();
      nodes.push({ id, kind: "step", stepNumber: numMatch?.[1], actionType: actionMatch?.[1], label, hasEnv });
    }
  }
  return nodes;
}
```

**Why It Works / Gotchas:**
- **Deterministic sizing:** Rendering parsed nodes as structured Tailwind cards with compact `24 px` SVG connectors shrank the 8-node flowchart bounding box from `2140 × 15520 px` (`4,378 px` card) to `512 × 504 px` inside a `540 px` container, preserving zoom (`60%–160%`), copy, and `View source / View diagram` toggles.
- **Non-destructive fence stripping:** Removing the `## Workflow Flowchart` + ` ```mermaid ` block only in the `<ReactMarkdown>` preview layer avoids duplicate diagrams while keeping raw `sop.markdown` intact for Copy and `.md` downloads.
- **Table containment:** Wrapping `<ReactMarkdown>` `<table>` elements in `overflow-x-auto` alongside `min-w-0` grid tracks eliminated horizontal overflow on both `1440×900` desktop and `375×812` mobile viewports.
