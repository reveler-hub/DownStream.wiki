# Twitch (`Downloaders/twitch/`)

Accepts VOD links (`twitch.tv/videos/<id>`), clip links
(`twitch.tv/<channel>/clip/<slug>` or `clips.twitch.tv/<slug>`), and
channel links (`twitch.tv/<channel>`, downloads the current live stream).
Invalid or unrecognized links are rejected before any network call. If a
channel link's streamer is offline, downloading offers to grab their most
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

## What you'll see for a link

Title, uploader, duration, views, upload date, live status, and the
available quality options. For a VOD, also:

- a chapters list (game/category changes during the broadcast) — pick a
  single chapter instead of the whole VOD, in the GUI's New Job form
  (shown once you've pasted a VOD link that has any)
- a warning if any segments are DMCA-muted (Twitch's copyright compliance
  system strips audio from segments containing detected copyrighted
  music, uniformly for every viewer — not something a login or
  subscription can recover)

## Chapter downloads

Instead of the whole VOD, DownStream can fetch just one chapter. It
grabs only the overlapping HLS segments concurrently
(`Downloaders/twitch/hls.py`), then re-encodes locally to the exact
chapter boundary for frame accuracy — ~70s for a 20-minute chapter in
testing, vs. 20+ minutes going through yt-dlp's own section-download
support, which forces a slow single-threaded `ffmpeg` read straight off
the network instead. Works against both of Twitch's segment packagings —
legacy MPEG-TS and fragmented MP4/CMAF (the newer one; segments prepend
the shared `#EXT-X-MAP` init segment before concatenation, required for
fMP4 to decode at all). Resumable: segments are staged in a folder next
to the output rather than a throwaway temp directory, using atomic
(write-then-rename) segment writes so a retry after an interruption
skips everything already on disk instead of starting over — the folder
is only removed after a fully successful encode.

## Cookies

Needed to fetch a working access token for VODs restricted to
subscribers. Only useful for a VOD you already have legitimate access to
(your own subscription); doesn't help with DMCA-muted segments. See
[Cookies From Browser](Cookies-From-Browser) for how DownStream finds
these for you automatically.
