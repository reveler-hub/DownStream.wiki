# Kick (`Downloaders/kick/`)

Everything below is the command-line form of this — most of it useful to
know either way (the offline-channel limitation, what a cancelled
download does), but if you're using the [GUI](GUI-Guide), the flags below
are just the New Job form's fields (Quality, Output directory, Concurrent
fragments, Cookies) and you don't need any of this to actually download
something.

```
python3 -m downstream info <kick-url> [-c COOKIES]
python3 -m downstream download <kick-url> [-o DIR] [-q QUALITY] [-N N] [-c COOKIES]
```

Accepts VOD links (`kick.com/<channel>/videos/<uuid>`), clip links
(`kick.com/<channel>/clips/clip_...` or `kick.com/<channel>?clip=clip_...`),
and channel links (`kick.com/<channel>`, downloads the current live stream
if there is one). Invalid or unrecognized links are rejected before any
network call. Kick's own formats are pre-muxed per quality like Twitch's
(no video/audio merge needed), but the format IDs themselves are just a
bare sequential index with no quality info in them, so `-q` matches
against each format's actual height instead — same approach as YouTube's
module, for a different underlying reason.

## No offline-channel VOD fallback, unlike Twitch/YouTube

yt-dlp only ships three Kick extractors — live, VOD-by-URL, and clips —
with nothing that can list a channel's VOD history.
`kick.com/<channel>/videos` isn't recognized as a listing page at all; it
silently falls through to the live-channel extractor's own regex (which
has no end-anchor) and just fails as "not live" again. Reimplementing
that listing against Kick's own undocumented API was deliberately
skipped rather than taking on a scraper yt-dlp itself doesn't support —
`download` on an offline channel just reports it's offline instead of
offering an alternative.

## Cancelling a live download

Same recovery as Twitch — see
[GUI Guide § Cancelling mid-download](GUI-Guide#cancelling-mid-download).
Kick hands a live capture to `ffmpeg` as one process the same way Twitch
does, so cancelling recovers the file cleanly instead of leaving a `.part`
temp file behind.

## Example

```
$ python3 -m downstream info https://kick.com/deenthegreat
Link type: channel
Title:      LOCKED-IN-ATHON DAY 41 OF 45 🔥 INTERNET BALL 🪩 2026-08-21 00:26
Uploader:   DeenTheGreat
Duration:   n/a (live)
Views:      16551
Upload date:20260820
Live:       True
Quality:    160p, 360p, 480p, 720p, 1080p
URL:        https://kick.com/deenthegreat

$ python3 -m downstream download https://kick.com/deenthegreat -q 360p -o ~/Videos
Downloading channel: https://kick.com/deenthegreat
Saved to: /home/you/Videos/DeenTheGreat/LOCKED-IN-ATHON ....mp4
```

`-c/--cookies` is there for subscriber-only VODs, following the same
`session_token`-cookie mechanism yt-dlp's own Kick extractor uses.
