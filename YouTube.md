# YouTube (`Downloaders/youtube/`)

Everything below is the command-line form of this — most of it useful to
know either way (the cookies requirement, what a cancelled download
recovers), but if you're using the [GUI](GUI-Guide), the flags below are
just the New Job form's fields (Quality, Output directory, Concurrent
fragments, Cookies) and you don't need any of this to actually download
something.

```
python3 -m downstream info <youtube-url> [-c COOKIES]
python3 -m downstream download <youtube-url> [-o DIR] [-q QUALITY] [-N N] [-c COOKIES]
```

Accepts video links (`youtube.com/watch?v=...`, `youtu.be/...`,
`/shorts/...`, `/live/...`) and channel links (`youtube.com/@handle`,
`/channel/UC...`, `/c/...`, `/user/...`, checks the channel's `/live` URL
— YouTube's own always-current redirect to whatever's live there, if
anything). Invalid or unrecognized links are rejected before any network
call. If a channel link isn't currently live, `download` offers to grab
their most recent upload instead — same UX as Twitch's offline-channel
fallback.

## `-c/--cookies` is close to required, not an edge case

Unlike Twitch (where cookies only matter for sub-only VODs), current
YouTube returns `HTTP 403 Forbidden` on the actual media fetch without a
real logged-in session — metadata-only lookups (`info`, live-status
checks) work fine with no cookies at all, but `download` needs a real
Netscape-format cookies.txt exported from a logged-in browser session to
get past the 403. This isn't a DownStream bug; it's current YouTube's own
anti-bot posture. `-b/--cookies-from-browser` (see
[Cookies From Browser](Cookies-From-Browser)) sidesteps the export step
entirely — point it at your already-logged-in browser instead.

## Live downloads capture from the actual start of the broadcast

Unlike Twitch — where a live download can only ever start from the moment
you hit "go," with no way to backfill what already aired — YouTube's
`--live-from-start` lets yt-dlp reconstruct the recording from the
beginning even if you start the download well after the stream began.
`download` turns this on automatically for any link that resolves to
something currently live. One consequence: for a long-running,
continuous 24/7 stream, the initial extraction (walking the recording
back to its actual start) can take a while — sometimes a minute or more
— with no progress shown until it actually starts fetching data.

## Recovering a cancelled download

Unlike Twitch/Kick (one `ffmpeg` process handles the whole live capture),
YouTube almost always downloads video and audio as two *separate*
streams, each to its own temp file — they only get merged into one final
file once *both* finish, a point a cancellation never reaches on its own.
Cancelling now recovers what it can anyway:

- if both a real video and a real audio partial exist, they're muxed
  together with `ffmpeg` — the same thing that would have happened on a
  normal successful finish;
- if only one stream had started, that one is kept alone (a silent
  video, or audio with no picture) rather than nothing — its filename
  keeps a `.f<format id>` marker so it's clear it's a single stream, not
  a complete download;
- if neither had any real data yet (cancelled during that initial
  walk-back, before anything was actually written), there's nothing to
  keep, and the temp files are just cleaned up.

This applies to both a live capture and a plain cancelled download of a
regular (non-live) video — the split video/audio download shape is the
same either way.

## Filenames

A finished download is named `<title>.<ext>` — no `[<video id>]` in the
name, once it's actually done. See
[GUI Guide § Filenames](GUI-Guide#filenames) for the id-collision
fallback.

## `info`

Prints the same fields as Twitch's (title, uploader, duration, views,
upload date, live status, available qualities) via the same `Quality:`
line format usable with `-q`. Quality labels are heights (`480p`,
`1080p`) rather than Twitch's raw format IDs, since YouTube's own format
IDs are opaque itags with no quality info encoded in them — `-q` still
accepts `best`/`worst` too.

## Example

```
$ python3 -m downstream info https://www.youtube.com/@LofiGirl
Link type: channel
Title:      lofi hip hop radio 📚 beats to relax/study to 2026-08-20 23:14
Uploader:   Lofi Girl
Duration:   n/a (live)
Views:      10768
Upload date:20260819
Live:       True
Quality:    144p, 240p, 360p, 480p, 720p, 1080p
URL:        https://www.youtube.com/watch?v=rFZHOHl-L8A

$ python3 -m downstream download https://www.youtube.com/@LofiGirl -c cookies.txt -o ~/Videos
Downloading channel: https://www.youtube.com/@LofiGirl
Saved to: /home/you/Videos/Lofi Girl/lofi hip hop radio ....mkv
```

One detail worth knowing: `merge_output_format: "mkv"` doesn't always
win — yt-dlp's own container-compatibility logic sometimes picks `.mp4`
for an h264+aac merge instead, since that combination is natively
mp4-compatible. That's a yt-dlp decision, not a DownStream bug —
`DownloadResult.path` always reflects the real file on disk regardless
of which container was chosen.
