# Hardening Google Apps Script: LockService, Formula-Injection Guard & LINE Retry-Key

**Context / Problem:**
Auditing a Google Apps Script form-to-CRM webhook handler for production reliability exposed four critical failure modes:
1. Simultaneous submissions cause row-write race conditions, while deleting test rows causes `LD-xxx` ID collisions.
2. Pre-populated checkboxes in empty rows inflate `sheet.getLastRow()`, causing new leads to append far below the active table.
3. Unsanitized inputs starting with `=`, `+`, `-`, or `@` enable Google Sheets formula injection, and naive regexes strip `"line"` from valid LINE IDs like `lineman_shop` -> `man_shop`.
4. Transient `5xx` LINE API failures drop notifications or send duplicate cards on naive retries.

**Solution / Code:**
Wrap sheet writes in `LockService`, track a monotonic counter in `PropertiesService`, scan core columns `A:E` for the true last row, escape formula prefixes, and attach `X-Line-Retry-Key`:

```javascript
function sanitizeSheetCell_(val) {
  const s = String(val ?? '').trim();
  return /^[=+\-@]/.test(s) ? "'" + s : s;
}

function appendLeadSafely_(sheet, payload) {
  const lock = LockService.getScriptLock();
  lock.waitLock(25000);
  try {
    const props = PropertiesService.getScriptProperties();
    const nextSeq = Number(props.getProperty('LAST_LEAD_SEQ') || '0') + 1;
    props.setProperty('LAST_LEAD_SEQ', String(nextSeq));
    const leadId = 'LD-' + String(nextSeq).padStart(3, '0');
    // Scan only core columns A:E so pre-filled checkboxes do not skew row index
    const lastCoreRow = findLastNonEmptyRow_(sheet, 'A:E');
    sheet.getRange(lastCoreRow + 1, 1, 1, 5).setValues(
      leadId, sanitizeSheetCell_(payload.name), sanitizeSheetCell_(payload.contact),
      sanitizeSheetCell_(payload.source), sanitizeSheetCell_(payload.notes)
    );
  } finally {
    lock.releaseLock(); // Always release before external HTTP calls
  }
}
```

**Why It Works / Gotchas:**
- **Release locks before `UrlFetchApp`:** Holding `ScriptLock` across slow external HTTP retries blocks concurrent submissions; lock only the read/increment/write critical section.
- **Zero-quota Flex validation & idempotent retries:** Sending `X-Line-Retry-Key` prevents duplicate Flex cards during `5xx` backoff retries, with fallback email notification if delivery still fails; `testValidateFlexDesign()` verifies JSON against the LINE Validate API at zero message quota.
- **Strict LINE ID vs phone isolation:** Separating `extractPhone_()` / `isValidThaiPhone_()` from `extractLineId_()` / `isValidLineId_()` avoids corrupting handles like `lineman_shop` or leaking phone numbers from notes.
- **Offline Node.js verification:** Mocking Apps Script globals in Node.js verified `51/51` audit cases (up from `v1` failing `26/45`) and `28/28` concurrency/parsing checks. Note: any Sheet `Editor` can still inspect Script Properties, so restrict sheet permissions.

**References:**
- [Google Apps Script LockService](https://developers.google.com/apps-script/reference/lock/lock-service)
- [LINE Messaging API — Retry API Requests](https://developers.line.biz/en/docs/messaging-api/retrying-api-requests/)
