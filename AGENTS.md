# auto-reject-cookies

A single-file userscript that clicks the "reject all" button on cookie
consent banners. It covers OneTrust, Cookiebot, TrustArc, Osano and Didomi,
with generic `id`, `aria-label` and text fallbacks.

It is a child repo of the `userscripts` collection
(`repos/own/public/userscripts/scripts/auto-reject-cookies`). The collection
builds the install catalog. This repo owns only the script.

## Layout

- `auto-reject-cookies.user.js`: the whole script, metadata block included.
- `okf/`: knowledge bundle. Start at [okf/index.md](okf/index.md).
- `README.md`: install, behavior, settings, known limits.
- `LICENSE`: MIT.

## Commands

There is no `package.json`, build, test suite or CI. These are the only
commands.

Syntax check (build/lint stand-in):

```sh
node --check auto-reject-cookies.user.js
```

Healthy output: nothing, exit code 0.

Install: open the raw URL in a browser with Tampermonkey, Violentmonkey or
ScriptCat:

`https://raw.githubusercontent.com/chirag127/auto-reject-cookies-userscript/main/auto-reject-cookies.user.js`

Healthy result: the manager shows its install dialog for
"Auto-reject cookie banners".

Manual test: turn on "Log hits to console" in the script menu, then load a
site with a cookie banner. Healthy console output looks like:

```text
[auto-reject-cookies] clicked selector #onetrust-reject-all-handler
```

## Constraints

- Bump `@version` for every user-visible change. Managers update through
  `@updateURL` only when the version increases.
- No floating launchers or on-page panels. Settings stay in the userscript
  manager menu (`GM_registerMenuCommand`).
- Keep it dependency-free and build-free.
- Keep the free behavior free. No API keys or paid services.
- Selector order matters: the first visible match wins per attempt. See
  [okf/architecture.md](okf/architecture.md) before changing `SELECTORS`.
- After a change here, commit and push this repo first. Then update the
  gitlink in the parent `userscripts` repo and rebuild its catalog there.

## Knowledge

Durable notes live in [okf/index.md](okf/index.md) (OKF v0.3):
architecture, commands and decisions.
