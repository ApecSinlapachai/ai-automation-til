# n8n Multi-Platform Router: MCP pinData Key-Quoting Fix & SDK Testing

**Context / Problem:**
When building and verifying a 2-pipeline, 11-node n8n multi-platform lead router and content distributor via the n8n Workflow SDK and Instance-Level MCP, two operational issues emerged:
1. Calling `test_workflow` via MCP with spaces in `pinData` node-name keys caused quote-wrapping mismatches (`"\"Node Name\""`), rejecting valid node names at runtime.
2. Meta permanently deprecated the Facebook Groups API (`publish_to_groups`), making browser-bot workarounds unsafe due to account-ban risk.

**Solution / Code:**
Rename every workflow node to underscore identifiers and reference them consistently in cross-node expressions, then validate and test via MCP before running the offline regression suite:

```json
{
  "pinData": {
    "Receive_Multi_Platform_Lead_Webhook": [
      {
        "json": {
          "source": "fb_group",
          "name": "Demo Lead",
          "phone": "089-999-8888",
          "utm_source": "fb_group"
        }
      }
    ]
  }
}
```

```javascript
// Cross-node expression using underscore node names (avoids MCP quote-wrapping bugs)
const existingRows = $('Read_Existing_CRM_Leads').all();

// Outbound distributor: Set v3.5 inline IIFE for deterministic UTM links
// (avoids unnecessary Code node overhead)
// Pipeline 2 fans out natively to X v2, Facebook Graph API v22.0, LinkedIn v1,
// and sends a ready-to-paste LINE dispatch for Facebook Groups.
```

**Why It Works / Gotchas:**
- **Underscore node names eliminate MCP serialization bugs:** Renaming all 11 nodes (e.g., `Read_Existing_CRM_Leads`, `Normalize_Lead_and_Check_Duplicates`, `Build_Platform_Copy_and_UTM_Links`) resolved `pinData` runtime rejection and kept `validate_workflow` at `valid: true` (`11` nodes, `2` Node Groups, `0` warnings).
- **Verified live & offline coverage:** `test_workflow` passed inbound routing in `21 ms` and outbound UTM/copy generation in `97 ms`, backed by `85/85` offline unit tests (`45/45` + `28/28` Apps Script suites + `12/12` n8n multi-platform checks).
- **Human-in-the-loop for deprecated APIs:** Instead of brittle UI bots for Facebook Groups, dispatching ready-to-paste copy with UTM parameters to LINE keeps posting at ~10 seconds with zero ban risk.
- **Native credentials only:** Using native n8n OAuth and `httpTemplatedCustomAuth` credentials avoids exposing `$env` secrets inside exported workflow JSON.

**References:**
- [fast-lead-automation Repository](https://github.com/ApecSinlapachai/fast-lead-automation)
- [n8n Documentation — Expressions & Workflow Testing](https://docs.n8n.io/)
