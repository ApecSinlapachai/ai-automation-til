# Google Docs API Bottom-to-Top vMerge Table Expansion and Atomic Sheets Locking

**Context / Problem:**
When generating dynamic multi-page documents via the Google Docs API in FastAPI, inserting rows top-to-bottom shifts downstream UTF-16 document indexes and corrupts subsequent writes. Tables with vertically merged summary columns (`vMerge`) also break row insertion unless unmerged first, while concurrent Google Sheets sequence allocation can issue duplicate document IDs or trigger formula injection under `USER_ENTERED`.

**Solution / Code:**
```python
def expand_table_with_vmerge(docs_client, doc_id: str, table_idx: int, extra_rows: list[tuple[str, ...]], base_rows: int = 4, header_rows: int = 2) -> None:
    # 1. Unmerge col 0 and insert extra rows below the last base row
    reqs = [{
        "unmergeTableCells": {
            "tableRange": {
                "tableCellLocation": {"tableStartLocation": {"index": table_idx}, "rowIndex": header_rows, "columnIndex": 0},
                "rowSpan": base_rows, "columnSpan": 1,
            }
        }
    }]
    reqs.extend({
        "insertTableRow": {
            "tableCellLocation": {"tableStartLocation": {"index": table_idx}, "rowIndex": header_rows + base_rows - 1, "columnIndex": 0},
            "insertBelow": True,
        }
    } for _ in range(len(extra_rows)))
    docs_client.documents().batchUpdate(documentId=doc_id, body={"requests": reqs}).execute()

    # 2. Re-fetch fresh UTF-16 indexes, write in descending index order, then re-merge
    doc = docs_client.documents().get(documentId=doc_id).execute()
    writes = sorted(collect_cell_insert_positions(doc, extra_rows), key=lambda p: p[0], reverse=True)
    final_reqs = [{"insertText": {"location": {"index": idx}, "text": text}} for idx, text in writes]
    final_reqs.append({
        "mergeTableCells": {
            "tableRange": {
                "tableCellLocation": {"tableStartLocation": {"index": table_idx}, "rowIndex": header_rows, "columnIndex": 0},
                "rowSpan": base_rows + len(extra_rows), "columnSpan": 1,
            }
        }
    })
    docs_client.documents().batchUpdate(documentId=doc_id, body={"requests": final_reqs}).execute()
```

**Why It Works / Gotchas:**
- **Bottom-to-top mutations prevent index drift:** Expanding lower tables before upper tables and sorting `insertText` by descending UTF-16 index (`reverse=True`) guarantees earlier edits never shift the target indexes of later operations in the same `batchUpdate`.
- **Audit template XML before coding:** Verifying `{{PLACEHOLDER}}` tokens (74/74) alongside `tblHeader`, `cantSplit`, and `vMerge` properties in exported DOCX/XML catches layout breakage before writing API code.
- **Sheets SSOT safety:** Guard sequence allocation with a per-`(spreadsheet_id, event_loop)` `asyncio.Lock` and always enforce `valueInputOption="RAW"` so leading-zero phone numbers, dashed IDs, and free text cannot trigger date coercion or formula evaluation.
- **Non-blocking OAuth in FastAPI:** Fail fast with `503 Service Unavailable` when OAuth tokens are missing on HTTP routes instead of launching an interactive desktop browser flow inside a web worker (verified with 15/15 `pytest` tests and live Google Workspace E2E PDF export).

**References:**
- [Google Docs API — Batch Updates & UTF-16 Indexes](https://developers.google.com/docs/api/how-tos/best-practices)
- [Google Sheets API — `valueInputOption`](https://developers.google.com/sheets/api/reference/rest/v4/ValueInputOption)
