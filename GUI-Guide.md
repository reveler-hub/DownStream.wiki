# GUI Guide

Launch it with `python3 -m downstream --gui` or by double-clicking
`DownStream-GUI.py` at the repo root. Either way it starts the local
server and opens `downstream/gui.html` in your default browser.

## Target: This Computer vs. Remote

The sidebar's **Target** switcher decides which DownStream instance every
action on the page talks to:

- **This Computer** — the instance you just launched, pre-filled with its
  own address and token. Nothing to configure.
- **Remote** — a *different* machine running `--remote` (see
  [Remote API](Remote-API)). Enter its Host/Port/Token and hit Connect;
  these are saved in this browser only. Meant for controlling a headless
  NAS/SBC from your own computer's browser.

## New Job

Paste a URL and DownStream probes it as you type (a few hundred ms after
you stop), showing the title, quality options, and whether cookies were
needed — all before you commit to downloading anything.

- **Quality** — a label from the probe's own quality list, or `best`/`worst`.
- **Output directory** — where the file gets saved.
  - Leave it blank to save next to wherever this DownStream instance is
    running.
  - Type a path directly, or click **Browse…** to pick one with your OS's
    native folder dialog — this opens *on the machine actually running the
    server* (your own computer for **This Computer**; the target machine
    for **Remote**, which fails cleanly with a message if that machine has
    no display, e.g. a headless NAS).
  - Whatever you set is remembered in this browser (`localStorage`) and
    pre-filled next time — you only need to set it once.
- **Concurrent fragments** — how many pieces of a fragmented download
  (DASH/HLS) to fetch in parallel.
- **Cookies** — auto-detected from whichever browser installed on the
  target machine looks most recently signed in; falls back to a manual
  file upload if none is found. See [Cookies From Browser](Cookies-From-Browser).
- **Auto Watch** — check this instead of downloading once. *Only works for
  channel links* (Twitch/YouTube/Kick — hidden entirely for an Instagram
  link, which has no channel/live concept). See [Auto Watch](Auto-Watch)
  for what happens next — the button itself relabels to **Watch** while
  this is checked, since it's a genuinely different action from a one-off
  download.

## Jobs

Every site gets its own column (Twitch / YouTube / Kick / Instagram),
sorted newest first. A card shows:

- **Watching — `<status>`** — a channel currently being auto-watched
  (checking/offline/live/downloading/error), with an **Auto** toggle and a
  **Stop** button. Sits above any real download jobs for that site. This
  is what replaced the old separate "Watched channels" page — everything
  now lives on this one Jobs view.
- **Download — Running** — a real download in progress, with a **Cancel**
  button.
- **Download — Done** — finished, with **Saved to: `<path>`** (an
  Instagram story-tray download can save several files in one job — see
  [Instagram](Instagram) — so its card can show more than one **Saved
  to:** line).
- **Download — Cancelled** — you (or the site's own failure handling)
  stopped it. If any real footage had already been captured, DownStream
  salvages it rather than leaving a stray temp file behind — see
  "Cancelling mid-download" below — and the card still shows
  **Saved to: `<path>`** for whatever was recovered.
- **Download — Error** — what went wrong, in plain text.

Click the **×** on any non-running card to dismiss it — this only hides
it in this browser (via `localStorage`), it doesn't touch the server's
job history, so it won't come back on reload but also isn't actually
deleted from the server's records.

### Errors

A **Download — Error** card shows exactly what went wrong, in plain
text — usually the underlying error from `yt-dlp` or the site itself,
not a DownStream-specific message. See
[Troubleshooting](Troubleshooting) for the common causes (cookie/
login-wall failures, a missing `deno`/`ffmpeg`/`curl_cffi`) and how to
tell them apart.

### Cancelling mid-download

Twitch and Kick live captures are handed to `ffmpeg` as one process — on
cancel, DownStream sends it `SIGINT` so it finalizes the file it's
already written instead of leaving it truncated, then renames it from
its temp `.part` name to the real filename.

YouTube almost always downloads video and audio as two *separate*
streams, each with its own temp file. On cancel, DownStream looks for
whatever real data exists for that video: if both a video and an audio
partial are there, it muxes them together with `ffmpeg` (the same thing
that would have happened on a normal successful finish); if only one
stream had started, it keeps that one alone (so you get a silent video,
or audio with no picture, rather than nothing) — its filename keeps a
`.f<format id>` marker so it's clear it's a single stream, not a
complete download. Either way, temp files that never got any real data
are just cleaned up.

Instagram downloads never go through `ffmpeg` at all — every item goes
through yt-dlp's own regular fragment downloader, the same as a Twitch/
Kick VOD or clip — so there's no salvage here either: a cancelled item's
leftover `.part` file is just left as-is.

## Filenames

A finished (or salvaged) download's file is named after the video's
title alone — `<title>.<ext>` — not `<title> [<video id>].<ext>`.
The id is still used internally while a download is in flight (it's the
only stable field for a live channel recording, whose title changes on
every extraction, and it's how a cancelled download's leftover temp
files get found), but it's dropped from the name once the file is
actually finished. If a clean name would collide with a *different*
already-existing file — most likely an earlier, different recording of
the same live channel, which shares the exact same title by design — the
id is kept instead of overwriting it.

Instagram is the one exception to this whole scheme — see
[Instagram § Filenames](Instagram#filenames): it uses the uploader's name
instead of the title by default (Instagram synthesizes a generic "Video
by `<user>`" title for most posts/stories), and a collision there gets a
plain `(2)`, `(3)`, ... counter instead of the video id.
