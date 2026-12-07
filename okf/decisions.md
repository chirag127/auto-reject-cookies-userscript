---
type: Reference
description: Design decisions evident in the auto-reject-cookies code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
verified: 2026-12-07
sources: ["auto-reject-cookies.user.js:4-16 (metadata)", "auto-reject-cookies.user.js:45-63 (selectors)", "auto-reject-cookies.user.js:102-109 (retry loop)"]
---

# Decisions

- **Selector order.** The code comment (user.js:45) says vendor selectors come first for fewest false positives. In practice the generic `button[id*="reject" i]` is 2nd, after OneTrust and ahead of Cookiebot, TrustArc, Osano and Didomi.
- **Text match only as fallback.** It runs only when no selector matches. Text over 40 characters is skipped to avoid long links.
- **Retry for about 5 s.** Banners often mount after `document-idle` (React/Vue, GTM, embeds). One immediate attempt plus up to 10 at 500 ms: 11 attempts.
- **First visible match wins per attempt.** An interval success stops retries; an immediate-call success does not, so more than one click per page is possible.
- **Settings reload the page.** Toggling a menu entry calls `location.reload()` so the new value applies.
- **Runs on all sites.** `@match *://*/*`; the kill switch is the opt-out.
- **Auto-update.** `@updateURL` and `@downloadURL` point to the `main` branch raw file. Managers only update when `@version` increases (now `0.1.0`).
