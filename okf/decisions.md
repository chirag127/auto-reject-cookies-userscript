---
type: Reference
description: Design decisions evident in the auto-reject-cookies code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
verified: 2026-12-07
sources: ["auto-reject-cookies.user.js:4-16 (metadata)", "auto-reject-cookies.user.js:45-63 (selectors)", "auto-reject-cookies.user.js:102-109 (retry loop)"]
---

# Decisions

- **Selector order.** OneTrust first, then the generic `button[id*="reject" i]` fallback, then Cookiebot, TrustArc `.call`, Osano and Didomi, then `aria-label`. The code comment now matches the actual order.
- **Text match only as fallback.** It runs only when no selector matches. Text over 40 characters is skipped to avoid long links.
- **Retry for about 5 s.** Banners often mount after `document-idle` (React/Vue, GTM, embeds). One immediate attempt plus up to 10 at 500 ms: 11 attempts.
- **One click per page load.** A successful click on the immediate attempt stops retries entirely, so a banner is clicked at most once per page load. An interval success also stops retries.
- **Settings reload the page.** Toggling a menu entry calls `location.reload()` so the new value applies.
- **Runs on all sites.** `@match *://*/*`; the kill switch is the opt-out.
- **Auto-update.** `@updateURL` and `@downloadURL` point to the `main` branch raw file. Managers only update when `@version` increases (now `0.1.1`).
