# Architecture Decision Matrix: Context Engineering vs. RAG vs. Fine-Tuning

**Context / Problem:**
Engineering teams frequently conflate Context Engineering, RAG, and Fine-Tuning—most commonly trying to fine-tune model weights on mutable business facts (pricing, inventory, SOPs), which immediately goes stale, slows iteration, and increases factual hallucination risk.

**Solution / Code:**
Treat the three approaches as complementary compute layers rather than competing alternatives, applying a **Hybrid Production Stack** (`Context Engineering` for orchestration + `RAG` for live facts + optional `Fine-Tuning` only for high-volume fixed formats):

| Dimension | Context Engineering | RAG (Retrieval) | Fine-Tuning (SFT / LoRA) |
| :--- | :--- | :--- | :--- |
| **System Analogy** | **RAM / Working Memory** | **Hard Disk / Live Database** | **Firmware / Model Weights** |
| **What It Changes** | Active token context per call | External facts & citations | Behavior, tone & output schema |
| **Data Freshness** | Real-time (per turn) | Real-time (on re-index) | Static until retrained |
| **Iteration Speed** | ~1 second (edit prompts/rules) | Minutes (re-index docs) | Slow (dataset + train + eval) |
| **Primary Failure Mode** | Context bloat / lost-in-middle | Retrieval noise / bad chunking | Stale facts / version lock-in |

```text
Production Rule of Thumb:
1. Mutable facts & citations needed?       ─▶ RAG (Hybrid Vector + Lexical + Re-rank)
2. Agent workflow, rules & token budget?   ─▶ Context Engineering (Compaction + Isolation)
3. Strict niche schema or massive volume?  ─▶ Fine-Tune a small model (only after 1 & 2)
```

**Why It Works / Gotchas:**
- **Context Engineering gives the fastest ROI:** Compaction, subagent context isolation, tool-result clearing, and keeping system prompt prefixes static (for KV-cache hits) improve reliability immediately without training pipelines.
- **RAG handles live knowledge safely:** Never fine-tune mutable facts into weights; pair Semantic Vector + Lexical search (`BM25`/`pg_trgm`) with Re-ranking, and use language-aware tokenization for unspaced scripts (e.g., Thai) so chunking does not split mid-word.
- **Fine-Tuning is a precision optimization:** Reserve SFT/LoRA/DPO for strict output schemas that exceed prompt few-shot budgets, on-premise small-model deployment, or distilling high-volume single-task classifiers to cut per-call cost and latency.

**References:**
- [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
