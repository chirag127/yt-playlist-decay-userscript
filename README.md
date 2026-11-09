# YT Playlist Decay

Ranks playlist rows by "will I ever watch this" and lists the worst offenders with their score and
duration. Read-only: it ranks, you decide.

## Where it runs

Playlist pages (`/playlist?list=…`) and the watch page when a playlist sidebar is open.

## Install

Read the [install guide](https://github.com/chirag127/userscript-install-guide), then:

```
https://github.com/chirag127/yt-playlist-decay-userscript/raw/main/yt-playlist-decay.user.js
```

Requires [`yt-core-lib`](https://github.com/chirag127/yt-core-lib), pulled in with `@require`.
You do not install the core yourself.

## How the score is built

0–100, and every term is something the page already shows:

| Fact | Effect |
|---|---|
| Resume / progress bar on the thumbnail (already started) | −penalty (default −60) |
| Duration over 60 min / 30–60 min / 10–30 min | +22 / +12 / +5 |
| Row sits in the top 40 | −25 |
| Row is 150th or deeper | +30 |
| Playlist has more than 300 rendered rows | +10 |

Unavailable rows are not scored here — that is `yt-playlist-prune-userscript`'s job.

## Use it

One toolbar button, **Decay**, opens a panel: the summary (rows, already started, total runtime,
how many score at or above your threshold) and then the top rows, highest score first, with `▶` for
already started and the duration.

## Settings

Exactly one context-menu entry, called **Settings…**:

| Setting | Default | Meaning |
|---|---|---|
| Rows to list | 80 | how many of the worst rows are drawn |
| Only list rows scoring at least | 40 | the threshold |
| Penalty for a video you already started | 60 | 0 ignores the resume bar entirely |

## Storage

None of its own. It reads the shared `ytk.settings` for the three knobs above.

## What it does NOT do

- It never removes, saves, reorders or otherwise changes anything — no InnerTube writes at all.
- It never fetches the full playlist: it scores the rows YouTube has actually rendered, so scroll
  or use the stats script's Deep scan before trusting a total.
- It has no AI step and makes no network requests.

## License

MIT
