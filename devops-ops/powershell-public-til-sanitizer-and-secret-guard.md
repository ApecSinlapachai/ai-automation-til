# PowerShell Public TIL Exporter: Status Gate, Secret Scanner & Wikilink Sanitizer

**Context / Problem:**
Maintaining technical notes in a private Obsidian vault while publishing selected entries to a public GitHub repository creates two risks: `git submodule` or raw `git subtree push` can leak internal `draft` files or credentials, and Obsidian `Label` wikilinks render as broken links on GitHub Web UI.

**Solution / Code:**
Use an isolated staging export script in PowerShell that gates on YAML `status: public`, strips frontmatter, converts wikilinks to plain labels, and aborts on secret/PII regex matches before pushing to a mirror repo:

```powershell
function Remove-YamlFrontmatter {
    param([string]$Text)
    return [regex]::Replace($Text, '(?s)\A---\r?\n.*?\r?\n---\r?\n*', '')
}

function Convert-ObsidianLinks {
    param([string]$Text)
    $out = [regex]::Replace($Text, '\[\[([^\]\|]+)\|([^\]]+)\]\]', '$2')
    return [regex]::Replace($out, '\[\[([^\]]+)\]\]', {
        param($m) ($m.Groups[1].Value -split '/')[-1]
    })
}

$LeakRules = @(
    @{ Name = "Google API Key"; Pattern = "AIza[0-9A-Za-z\-_]{35}" },
    @{ Name = "LLM API Key";    Pattern = "sk-(?:proj-)?[0-9A-Za-z\-_]{24,}" },
    @{ Name = "GitHub PAT";     Pattern = "gh[pousr]_[0-9A-Za-z]{36}" },
    @{ Name = "Bearer Token";   Pattern = "Bearer\s+[A-Za-z0-9\-\._~\+\/]{20,}" }
)

foreach ($rule in $LeakRules) {
    if ($sanitized -match $rule.Pattern) {
        throw "ABORT [SECRET]: Potential $($rule.Name) detected"
    }
}
```

**Why It Works / Gotchas:**
- **Single source of truth without dual-writing:** All drafting stays in the private vault while only `status: public` files enter a clean staging directory (`$env:TEMP`) for `--force` mirror pushes.
- **Deterministic pre-commit guardrails:** Running `-DryRun` previews exported files, checks README index parity, and fails fast on secrets, PII, or non-English prose outside fenced code blocks before any `git init` or push executes.
- **Mirror-only trade-off:** Because staging creates a fresh commit on push with `--force`, treat the public repo strictly as a read-only output mirror and never add it as a remote on the private vault.

**References:**
- [GitHub Docs — Removing Sensitive Data / Secret Scanning](https://docs.github.com/en/code-security/secret-scanning)
