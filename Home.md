# DownStream Wiki

DownStream is a multi-site video downloader. `downstream` is a thin core
that looks at a URL, figures out which site it belongs to, and hands off
entirely to that site's own downloader — Twitch, YouTube, and Kick are
implemented so far, all built on top of `yt-dlp`. See the
[README](https://github.com/reveler-hub/DownStream#readme) for setup and
a quick-start.

This wiki covers everything past the quick-start: the GUI in full, the
`--remote` HTTP API, per-site details and limitations, cookies, and the
auto-watch feature.

## Pages

- **[GUI Guide](GUI-Guide)** — the New Job form, the Jobs page, Auto Watch,
  the folder picker, and what happens when you cancel a download
- **[Remote API](Remote-API)** — the `--remote`/`--gui` HTTP+JSON API
- **[Twitch](Twitch)** — VOD/clip/channel links, chapters, DMCA muting,
  live-download limitations
- **[YouTube](YouTube)** — cookies requirement, `--live-from-start`,
  recovering a cancelled download
- **[Kick](Kick)** — VOD/clip/channel links, known limitations
- **[Cookies From Browser](Cookies-From-Browser)** — `-b/--cookies-from-browser`,
  the GUI's auto-detection, and getting a cookies file for a headless
  `--remote` box
- **[Auto Watch](Auto-Watch)** — watch a channel and auto-download the
  moment it goes live
- **[Architecture](Architecture)** — module layout, and ideas worth
  borrowing from other tools
