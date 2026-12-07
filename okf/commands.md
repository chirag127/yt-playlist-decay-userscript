---
type: Reference
description: Offline checks for the YT Playlist Decay userscript with healthy output.
tags: [commands, verification]
generated: { by: claude-code, at: 2026-12-07 }
---

# Commands

No package.json and no test suite. Run these from the repo root. All verified on 2026-12-07.

## Syntax check

```bash
node --check yt-playlist-decay.user.js
```

Healthy output: nothing, exit code 0.

## Exactly one menu entry

```bash
grep -c "GM_registerMenuCommand('Settings…', settingsPopup);" yt-playlist-decay.user.js
```

Healthy output: `1`

## No innerHTML

```bash
grep -c "innerHTML" yt-playlist-decay.user.js
```

Healthy output: `0` (grep exits 1 when the count is 0).

## Run

There is no local run command. Install the script in a userscript manager and open a YouTube playlist, then click **Decay**.
