---
type: Reference
description: Commands to install and check the userscript.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
verified: 2026-12-07
sources: ["auto-reject-cookies.user.js:1-17 (metadata)"]
---

# Commands

There is no package.json, test suite or build. These are the only commands.

## Syntax check

```sh
node --check auto-reject-cookies.user.js
```

Healthy output: nothing, exit code 0. Verified on 2026-12-07.

## Install

Open the raw URL in a browser with Tampermonkey, Violentmonkey or ScriptCat:

`https://raw.githubusercontent.com/chirag127/auto-reject-cookies-userscript/main/auto-reject-cookies.user.js`

Healthy result: the manager shows its install dialog for "Auto-reject cookie banners".

## Manual test

Turn on "Log hits to console" in the script menu, then load a site with a cookie banner. Healthy output in DevTools console:

```text
[auto-reject-cookies] clicked selector #onetrust-reject-all-handler
```

The selector or text depends on the site. Not run here (needs a browser).
