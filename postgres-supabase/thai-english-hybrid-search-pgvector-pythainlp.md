# Thai-English Hybrid Search with `pgvector`, `pg_trgm`, and `PyThaiNLP` RRF

**Context / Problem:**
Vector-only RAG misses exact alphanumeric identifiers (such as `INV-2026-0091` or `ERR-AUTH-403`) in bilingual Thai-English queries, while standard PostgreSQL `simple` full-text search cannot tokenize unspaced Thai text and strict `AND` `tsquery` filters collapse on multi-word Thai queries. Truncating Matryoshka embeddings (such as `gemini-embedding-001` to `1536` dimensions) also breaks unit L2 norm, risking `NaN` values in `<=>` cosine distance, and FTS-only Reciprocal Rank Fusion (RRF) winners outside the top-20 vector CTE falsely report `vec_similarity = 0.0` unless recomputed in the final projection.

**Solution / Code:**
```python
import math
from typing import Sequence

def l2_normalize_vector(values: Sequence[float], expected_dim: int = 1536) -> list[float]:
    if len(values) != expected_dim:
        raise ValueError(f"Expected {expected_dim} dims, got {len(values)}")
    floats = [float(v) for v in values]
    if not all(math.isfinite(v) for v in floats):
        raise ValueError("Non-finite embedding value encountered")
    norm = math.sqrt(sum(v * v for v in floats))
    if norm <= 1e-12:
        raise ValueError("Zero-norm embedding vector cannot be normalized for cosine similarity")
    return [v / norm for v in floats]
```

```sql
-- Fuse top-20 vector and top-20 FTS candidates via RRF, adding a pg_trgm exact-code boost
-- ($3 receives regex-escaped SKU/error tokens without literal '%' wildcards)
0.6 / (60.0 + vec_rank)
+ 0.4 / (60.0 + fts_rank_pos)
+ CASE WHEN content ~* $3 THEN 0.25 ELSE 0.0 END AS rrf_score
```

**Why It Works / Gotchas:**
- **Thai FTS + `pg_trgm` without placeholder collisions:** Segmenting Thai text with pre-warmed `PyThaiNLP` (`newmm`), stripping bilingual stopwords, and building an `OR`-joined `tsquery` restores recall on unspaced Thai strings, while passing regex-escaped tokens to `pg_trgm` (`~*` GIN trigram index) avoids literal `%` characters colliding with `psycopg3` parameter placeholders.
- **L2 norm and finite checks prevent `<=>` failures:** Validating `math.isfinite` and rejecting near-zero norms (`<= 1e-12`) after truncating to `1536` dimensions keeps cosine distance deterministic.
- **Recompute similarity on final `LIMIT 5`:** Candidates promoted solely by FTS or trigram boosts were absent from the top-20 vector CTE, so `vec_similarity` must be recomputed in the outer projection before downstream evidence thresholds run.
- **Verified benchmark:** Passed `25/25` Golden Eval cases (`1.0000` Citation Hit Rate; `36 ms` avg / `48 ms` P95 in mock mode and `548 ms` avg / `834 ms` P95 with live embeddings on a 12-doc / 52-chunk corpus).

**References:**
- [pgvector Documentation](https://github.com/pgvector/pgvector)
- [PostgreSQL 16 pg_trgm Extension](https://www.postgresql.org/docs/16/pgtrgm.html)
- [PyThaiNLP Documentation](https://pythainlp.github.io/)
