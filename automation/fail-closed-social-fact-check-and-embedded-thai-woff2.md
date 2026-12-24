# Fail-Closed Social Fact-Check Validator and Zero-Network Thai WOFF2 Embedding

**Context / Problem:**
When automating multi-platform social content (Facebook, X, TikTok, YouTube Shorts) for public-sector job listings, naive regex scanning over free-form prose triggers false positives on helper text (e.g., countdown phrases), different platforms enforce conflicting URL rules, and loading Thai web fonts from a CDN in headless Chromium causes network flakiness and faux-bold tone-mark clipping.

**Solution / Code:**
```ts
const RAW_URL_REGEX = /https?:\/\/\S+/i;
const AD_YEAR_IN_THAI_TEXT_REGEX = /\b20[2-3]\d\b/;

export function checkPlatformCopyPolicies(captions: {
  facebook: { text: string; first_comment: string; link_placement: "in_comment" | "in_post"; url_with_utm: string };
  x: { text: string; url_with_utm: string };
  tiktok: { text: string; url_with_utm: string };
  youtube_shorts: { title: string; description: string; url_with_utm: string };
}): string[] {
  const failures: string[] = [];

  if (captions.facebook.link_placement === "in_comment") {
    if (!captions.facebook.first_comment.includes(captions.facebook.url_with_utm)) {
      failures.push("facebook.first_comment missing url_with_utm");
    }
  }
  if (!captions.x.text.includes(captions.x.url_with_utm)) {
    failures.push("x.text missing url_with_utm");
  }
  if (!captions.youtube_shorts.description.includes(captions.youtube_shorts.url_with_utm)) {
    failures.push("youtube_shorts.description missing url_with_utm");
  }
  if (RAW_URL_REGEX.test(captions.tiktok.text)) {
    failures.push("tiktok.text must not contain raw URLs");
  }

  for (const text of [captions.facebook.text, captions.facebook.first_comment, captions.x.text, captions.tiktok.text]) {
    const proseOnly = text.replace(/https?:\/\/\S+/gi, "");
    if (AD_YEAR_IN_THAI_TEXT_REGEX.test(proseOnly)) {
      failures.push("Detected AD year (202x) in Thai copy; expected Buddhist Era");
    }
  }
  return failures;
}
```

**Why It Works / Gotchas:**
- **Structured diffing beats prose scraping:** Compare structured `facts[]` (`salary_text`, `vacancies_text`, `close_date_th`, `kor_por`) 1:1 against `source_snapshot[]` rather than scraping numbers out of captions.
- **Platform URL invariants:** Keep `url_with_utm` in structured JSON for every platform, enforce it in `first_comment` (Facebook), `.text` (X, `<= 280` `t.co`-weighted chars), and `.description` (YouTube Shorts), and explicitly forbid raw URLs in TikTok captions.
- **Zero-network Thai fonts in Playwright:** Embed self-hosted `WOFF2` weights (`400`, `700`, `800`) as Base64 data URIs with `font-synthesis: none` and `line-height >= 1.5` (body) to eliminate faux weights and clipped Thai tone marks.
- **Private feed contract:** Decouple web hosting from Playwright/FFmpeg automation using a read-only feed secured with `crypto.timingSafeEqual` that emits both canonical enum `*_code` fields and preformatted `*_label` strings.
- **Verified outcome:** Phase 0 bootstrap passed `tsc --noEmit` (0 errors) and Vitest (4 test files / 23 unit tests covering schemas, `Asia/Bangkok` normalization, 9 fail-closed rules, and Base64 WOFF2 embedding).

**References:**
- [Node.js `crypto.timingSafeEqual`](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b)
- [MDN `font-synthesis`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-synthesis)
