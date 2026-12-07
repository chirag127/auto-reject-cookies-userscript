---
type: Reference
description: Design decisions evident in the auto-reject-cookies code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Vendor selectors first.** Code comment: fewest false positives. Generic fallbacks come later.
- **Text match only as fallback.** It runs only when no selector matches. Text over 40 characters is skipped to avoid long links.
- **Retry for 5 s.** Banners often mount after `document-idle` (React/Vue, GTM, embeds). 10 attempts at 500 ms.
- **First visible match wins.** One click per page, then stop.
- **Settings reload the page.** Toggling a menu entry calls `location.reload()` so the new value applies.
- **Runs on all sites.** `@match *://*/*`; the kill switch is the opt-out.
- **Auto-update.** `@updateURL` and `@downloadURL` point to the `main` branch raw file.
