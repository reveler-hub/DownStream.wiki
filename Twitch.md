# Twitch (`Downloaders/twitch/`)

Everything below is the command-line form of this — most of it useful to
know either way (limitations, what a cancelled download does), but if
you're using the [GUI](GUI-Guide), the flags below are just the New Job
form's fields (Quality, Output directory, Concurrent fragments, Cookies)
and you don't need any of this to actually download something.

```
python3 -m downstream info <twitch-url> [-c COOKIES]
python3 -m downstream download <twitch-url> [-o DIR] [-q QUALITY] [-N N] [-c COOKIES] [--chapter N]
```

Accepts VOD links (`twitch.tv/videos/<id>`), clip links
(`twitch.tv/<channel>/clip/<slug>` or `clips.twitch.tv/<slug>`), and
channel links (`twitch.tv/<channel>`, downloads the current live stream).
Invalid or unrecognized links are rejected before any network call. If a
channel link's streamer is offline, `download` offers to grab their most
recent VOD instead.

## Live downloads can't resume after an interruption

yt-dlp hands live Twitch downloads off to `ffmpeg` as an external process
(not its own fragment-tracking downloader, which is what does support
resuming), so a retry after a network hiccup just overwrites the file
with a fresh capture starting from the current live moment — whatever
aired during the gap is gone, not preserved. The output filename for a
channel link deliberately omits the volatile per-extraction timestamp
yt-dlp appends to live titles, so at least retries overwrite one stable
file instead of piling up orphaned partial files under a new name each
time — but it's still a restart, not a true resume. If you need a
complete recording, downloading the VOD afterward (once Twitch has
finished processing it) is the reliable option, assuming the streamer
has VOD recording enabled.

## Cancelling a live download

Cancelling a running live capture sends `ffmpeg` `SIGINT` first, so it
finalizes the file it's already written instead of leaving it corrupt,
escalating to a hard kill if it doesn't exit — the resulting file is
renamed from its temp `.part` name to the real filename, so what you get
is a clean, fully playable clip of whatever had already aired. See
[GUI Guide § Cancelling mid-download](GUI-Guide#cancelling-mid-download)
for the full picture (this same recovery applies to Kick, and to
YouTube in its own shape).

## `info`

Looks the link up via `yt-dlp` and prints title, uploader, duration,
views, upload date, live status, and the available quality options
(format IDs usable with `download`'s `-q` flag) — without downloading
anything. For a VOD, it also prints:

- a `Chapters:` list (game/category changes during the broadcast) — the
  index numbers are usable with `download`'s `--chapter` flag
- a warning if any segments are DMCA-muted (Twitch's copyright compliance
  system strips audio from segments containing detected copyrighted
  music, uniformly for every viewer — not something a login or
  subscription can recover). `download` prints the same warning after
  finishing a VOD.

## `download`

- `-o/--output` — directory to save into (default: current directory)
- `-q/--quality` — a quality label from `info`'s `Quality:` line (e.g.
  `480p`), or `best`/`worst` (default: `best`)
- `-N/--concurrent-fragments` — how many video fragments to fetch in
  parallel (default: 4)
- `--chapter N` — download only chapter N (1-based, from `info`'s
  `Chapters:` list) instead of the whole VOD. Fetches just the overlapping
  HLS segments concurrently (`Downloaders/twitch/hls.py`), then re-encodes
  locally to the exact chapter boundary for frame accuracy — ~70s for a
  20-minute chapter in testing, vs. 20+ minutes going through yt-dlp's own
  section-download support, which forces a slow single-threaded `ffmpeg`
  read straight off the network instead. Works against both of Twitch's
  segment packagings — legacy MPEG-TS and fragmented MP4/CMAF (the newer
  one; segments prepend the shared `#EXT-X-MAP` init segment before
  concatenation, required for fMP4 to decode at all). Resumable: segments
  are staged in a `.<output filename>.segments/` folder next to the
  output rather than a throwaway temp directory, using atomic
  (write-then-rename) segment writes so a retry after an interruption
  skips everything already on disk instead of starting over — the folder
  is only removed after a fully successful encode.

Both subcommands accept `-c/--cookies FILE` — a Netscape-format
cookies.txt for a logged-in Twitch session, needed to fetch a working
access token for VODs restricted to subscribers. Only useful for a VOD
you already have legitimate access to (your own subscription); doesn't
help with DMCA-muted segments. `-b/--cookies-from-browser BROWSER` is an
alternative to `-c` that needs no exported file at all — see
[Cookies From Browser](Cookies-From-Browser).

## Example

```
$ python3 -m downstream info https://www.twitch.tv/videos/2849711756
Link type: vod
Title:      next stream Tuesday - Gone August 19th - 24th
Uploader:   LIRIK
Duration:   7:15:00
Views:      197909
Upload date:20260818
Live:       False
Quality:    Audio Only, 160p, 360p, 480p, 720p, 1080p
URL:        https://www.twitch.tv/videos/2849711756

$ python3 -m downstream download https://www.twitch.tv/videos/2849711756 -o ~/Videos
Downloading vod: https://www.twitch.tv/videos/2849711756
Saved to: /home/you/Videos/LIRIK/next stream Tuesday - Gone August 19th - 24th.mp4
```
