# DownStream Wiki

DownStream is a multi-site video downloader with a browser GUI, for
Twitch, YouTube, Kick, and Instagram (posts/reels/IGTV and stories, video
only) — built on `yt-dlp` under the hood, but the GUI is the point (and
`--remote`, for running it headless on a NAS/SBC controlled from a GUI
elsewhere). There's no terminal `info`/`download` command for a URL, on
any site — `--gui` and `--remote` are the only two flags that matter; see
the [README](https://github.com/reveler-hub/DownStream#readme) for setup
and a quick-start.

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
- **[Instagram](Instagram)** — posts/reels/IGTV, stories, why photos
  aren't supported, cookies requirement
- **[Cookies From Browser](Cookies-From-Browser)** — `-b/--cookies-from-browser`,
  the GUI's auto-detection, and getting a cookies file for a headless
  `--remote` box
- **[Auto Watch](Auto-Watch)** — watch a channel and auto-download the
  moment it goes live
- **[Architecture](Architecture)** — module layout, and ideas worth
  borrowing from other tools
- **[Troubleshooting](Troubleshooting)** — cookie/login-wall errors, and
  missing `deno`/`ffmpeg`/`curl_cffi`
