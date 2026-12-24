# Apps Script Thai Phone Normalization, Fuzzy Form Parser & Dynamic LINE Flex

**Context / Problem:**
End-to-end testing of a Google Form -> Google Sheets -> LINE Messaging API lead pipeline revealed three production failures:
1. Google Sheets parses phone inputs as numbers and strips the leading `0`, breaking duplicate checks and `tel:` links.
2. Minor edits to form question labels break exact `e.namedValues` key lookups, and copy-pasted tokens with spaces or a `Bearer ` prefix cause `401` errors.
3. Users sometimes enter a LINE ID instead of a phone number, breaking static `tel:` call buttons on LINE Flex cards.

**Solution / Code:**
Enforce plain text (`@`) on the contact column, resolve fields via a 3-tier fallback (`Exact -> Fuzzy Keyword -> e.values Regex`), normalize `+66`/formatting, sanitize the Bearer token, and render a dynamic CTA button:

```javascript
function normalizeThaiPhone_(raw) {
  const digits = String(raw || '').replace(/\D/g, '');
  if (digits.startsWith('66') && digits.length >= 11) {
    return '0' + digits.slice(2); // e.g. +66899998888 -> 0899998888
  }
  return digits;
}

// Enforce plain-text column format before writing contact data
sheet.getRange(row, 4).setNumberFormat('@');

// Prevent 401 errors from accidental whitespace or duplicate "Bearer " prefix
const rawToken = PropertiesService.getScriptProperties()
  .getProperty('LINE_CHANNEL_ACCESS_TOKEN') || '';
const token = rawToken.trim().replace(/^Bearer\s+/i, '');

// Dynamic LINE Flex CTA: blue tel: button for phone, green add-LINE button for LINE ID
const action = isPhone
  ? { type: 'uri', label: 'Call Lead', uri: `tel:${normalizedPhone}` }
  : { type: 'uri', label: 'Add LINE', uri: `https://line.me/ti/p/~${encodeURIComponent(lineId)}` };
```

**Why It Works / Gotchas:**
- **Plain-text `@` formatting preserves leading zeros:** Calling `setNumberFormat('@')` on the contact column stops Sheets from coercing `089-999-8888` into `899998888` before duplicate comparison runs.
- **3-tier parser survives form edits:** `pickFieldByKeywords_()` plus `findPhoneInValues_()` / `findEmailInValues_()` scanning `e.values` prevents silent field loss when form headers change slightly.
- **Visual duplicate signaling:** Switching the Flex card header color between new leads (`#0F172A`) and duplicates (`#92400E` / `#EA580C`) lets sales teams spot repeat inquiries immediately.
- **Keep secrets in Script Properties:** Store `LINE_CHANNEL_ACCESS_TOKEN` and `LINE_TARGET_ID` in `PropertiesService.getScriptProperties()`, never hardcoded in source.

**References:**
- [Google Apps Script PropertiesService](https://developers.google.com/apps-script/reference/properties/properties-service)
- [LINE Messaging API — Flex Message](https://developers.line.biz/en/docs/messaging-api/using-flex-messages/)
