# Tiered Gemini Routing & Deterministic 429 Fallbacks for Free-Tier RAG

**Context / Problem:**
Routing every RAG FAQ and ticket-triage request to a flagship LLM exhausts free-tier daily quotas (`429 RESOURCE_EXHAUSTED`) rapidly on public unauthenticated demos. Additionally, open `dict[str, str]` fields in Pydantic v2 models emit JSON Schema `additionalProperties`, which `google-genai` structured output (`response_schema`) rejects.

**Solution / Code:**
Split traffic across a tiered model ladder (`gemini-3.5-flash-lite` -> `gemini-3.1-flash-lite` -> `gemini-3.8-flash` for routine queries; direct `gemini-3.8-flash` escalation for multi-document, comparison, or PDPA triage), backstop quota exhaustion with a deterministic extractive fallback, and wrap open entity dictionaries in an explicit flat Pydantic submodel:

```python
from pydantic import BaseModel

class TriageExtractedEntitiesLLM(BaseModel):
    """Explicit fields prevent additionalProperties rejection in Gemini response_schema."""
    invoice_id: str | None = None
    org_id: str | None = None
    error_code: str | None = None
    sku: str | None = None
    incident_id: str | None = None

    def to_dict(self) -> dict[str, str]:
        raw = {
            "invoice_id": self.invoice_id,
            "org_id": self.org_id,
            "error_code": self.error_code,
            "sku": self.sku,
            "incident_id": self.incident_id,
        }
        return {k: v.strip() for k, v in raw.items() if isinstance(v, str) and v.strip()}
```

**Why It Works / Gotchas:**
- **Quota & latency preservation:** Routing standard queries to Flash-Lite tiers first saves daily rate-limit headroom for gray-zone, comparison, and multi-entity extraction requests.
- **Zero-crash `429` degradation:** When all Gemini tiers hit `429 RESOURCE_EXHAUSTED`, falling back to deterministic grounded extractive RAG and rule-based triage keeps responses grounded in retrieved chunks rather than failing HTTP requests.
- **Schema compatibility & live verification:** Explicit flat submodels eliminate `additionalProperties` schema errors while mapping cleanly back to internal `dict[str, str]` domain models via `.to_dict()`. Verified against a 25-case live production Golden Eval Gate (`25/25` passing, `1.0000` JSON Schema pass rate, `767 ms` avg / `1516 ms` P95 latency).

**References:**
- [Google Gemini API Structured Outputs](https://ai.google.dev/gemini-api/docs/structured-output)
