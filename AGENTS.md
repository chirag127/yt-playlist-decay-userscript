# yt-playlist-decay

Read the collection [AGENTS.md](../../AGENTS.md) first.

## What this repo is

One userscript, one job: rank the rows of a playlist by how unlikely the user is to ever watch
them. Strictly read-only.

## Non-negotiables

1. **Exactly one context-menu entry**, `Settings…`, calling `Ytk.openSettings` — nothing else.
2. **No `innerHTML`.** The ranking is drawn with `Ytk.kv`, `Ytk.note` and `Ytk.h`.
3. **Shared toolbar only:** `Ytk.mountToolbar([{ label: 'Decay', run: decay }])`.
4. **Reads only.** No `addVideos`, `removeVideos`, `createPlaylist`, no click on a row's menu.
   If a future change wants to act on the ranking, it belongs in a different repo.
5. **Core is required, pinned:** `@require …/yt-core-lib-1.4.0.js`. Duration parsing is
   `Ytk.parseDuration` and the lockup row shape is `Ytk.lockupToItem`; do not re-implement either.
6. **Every weight stays visible.** The panel states in one sentence what moves the score, and the
   README has the weights table. A ranking the user cannot explain is a bug.

## Why the code looks the way it does

- **Two row shapes.** `yt-lockup-view-model` carries its id in `node.contentId` and its duration in
  the view-model's `content`/`text`/`simpleText` strings; legacy `ytd-playlist-video-renderer` rows
  put the duration in `#time-status #text`. `durationOf()` tries the lockup view model, then
  `Ytk.deepTexts(node.data)`, then the legacy badge, then any anchor whose text matches
  `/^\d{1,2}:\d{2}(?::\d{2})?$/`.
- **Depth uses the rendered order**, `index / (rows.length - 1)`, so a partially scrolled playlist
  still produces a usable ranking, just over a shorter list.
- **Unknown durations get 0.15 of the length weight**, not zero: a row with no duration is more
  suspicious than a five-minute one, and the panel says the ranking is therefore conservative.
- **`num()` exists for a reason.** Script-specific keys are read from `raw()`
  (`Ytk.storeGet('settings', {})`) because `Ytk.settings()` only returns the core's own `DEFAULTS`
  keys. `num()` reads them without `|| default`, which would turn a stored `0` into the default.
- **Field defaults come from storage.** `openSettings` resolves each field through
  `Ytk.settings()`, so a `decay*` key cannot be seen there; each `def` is seeded from `raw()` so the
  popup shows the saved value instead of a hard-coded default.
- **Settings survive because of `onSave`.** Core 1.3.0's save path rebuilds `ytk.settings` from the
  core defaults and drops unknown keys. The `onSave` merge restores `decayMinScore`,
  `decayMaxRows` and `decayLongMinutes`.
- **The AI grants stay.** The settings popup renders the shared AI section, which calls
  `GM_xmlhttpRequest`; without `@grant GM_xmlhttpRequest` + `@connect *` its test fails.

## Verification before claiming a change works

```bash
node --check yt-playlist-decay.user.js
grep -c "GM_registerMenuCommand('Settings…', settingsPopup);" yt-playlist-decay.user.js   # 1
grep -c "innerHTML" yt-playlist-decay.user.js                                            # 0
```

Then sanity-check the arithmetic on a real playlist: a watched row must rank below an unwatched row
at the same depth, a 2-hour row must outrank a 3-minute row at the same depth, and the row count in
the panel must never exceed `decayMaxRows`. Static checks alone are not a live test.

## Why this file remains

These rules preserve this script's platform-specific behavior and compatibility boundaries; the collection guide does not define them.

## Local syntax check

Run `node --check yt-playlist-decay.user.js` from this repository. This checks syntax, not installed or live-site behavior.
