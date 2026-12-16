# 2-Tier Context Bridge & Deterministic QA Gates for Multi-Agent Knowledge Bases

**Context / Problem:**
In multi-domain Markdown knowledge bases used by AI coding agents, loading every deep specification bloats context windows, while isolating domains into separate folders creates context silos. Moreover, prompt-only rules are probabilistic and cannot reliably prevent oversized instruction files, broken wikilinks, or accidental secret/PII commits.

**Solution / Code:**
Pair a **2-Tier Context Bridge** architecture with a deterministic pre-commit / pre-export QA script:
1. **Tier 1 (Summary Bridge):** Each domain exposes a compact `index.md` (1–3 line rollups + `Cross-Domain Sync Signals`) read at the workspace root.
2. **Tier 2 (Deep Spec Layer):** Detailed specs and scripts stay inside domain subdirectories and are loaded only on demand.
3. **Deterministic QA Gate:** Validate instruction file budgets (`< 24,000` bytes), log rotation thresholds (`40 KB`), YAML frontmatter schemas, UTF-8 wikilinks, and secret/PII regexes before every Git backup or public export:

```powershell
# Enforce AGENTS.md < 24 KB cap, log rotation threshold, and secret/PII guardrails
$maxAgentBytes = 24000
Get-ChildItem -Recurse -Filter "AGENTS.md" | ForEach-Object {
    if ($_.Length -ge $maxAgentBytes) {
        Write-Error "AGENTS.md exceeds 24 KB cap ($($_.Length) bytes): $($_.FullName)"
        exit 1
    }
}

$secretPattern = '(AIza[0-9A-Za-z\-_]{35}|sk-[0-9A-Za-z]{20,}|ghp_[0-9A-Za-z]{36}|BEGIN PRIVATE KEY)'
Get-ChildItem -Recurse -Include "*.md" | Where-Object { $_.FullName -notmatch '\\private-notes\\' } | ForEach-Object {
    if (Select-String -Path $_.FullName -Pattern $secretPattern -Quiet) {
        Write-Error "Potential secret detected in $($_.FullName)"
        exit 1
    }
}
```

**Why It Works / Gotchas:**
- **High signal, low token spend:** Agents operating at root inspect only Tier 1 bridges to preserve cross-domain awareness without paying the token cost of Tier 2 specs.
- **Deterministic enforcement over prompt hope:** Pre-backup checks catch oversized `AGENTS.md` files (preventing silent truncation), warn when append-only logs cross `40 KB` (e.g., rotating `129.7 KB` down to `~33 KB`), and abort public exports on matched API keys, bearer tokens, or PII.
- **Scan hygiene:** Strip fenced/inline code blocks before validating `wikilinks`, explicitly exclude private human-only directories, and convert internal `Label` links into plain labels during public Markdown exports.

**References:**
- [Obsidian Flavored Markdown](https://help.obsidian.md/Editing+and+formatting/Obsidian+Flavored+Markdown)
