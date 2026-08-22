# Kick (`Downloaders/kick/`)

Accepts VOD links (`kick.com/<channel>/videos/<uuid>`), clip links
(`kick.com/<channel>/clips/clip_...` or `kick.com/<channel>?clip=clip_...`),
and channel links (`kick.com/<channel>`, downloads the current live stream
if there is one). Invalid or unrecognized links are rejected before any
network call. Kick's own formats are pre-muxed per quality like Twitch's
(no video/audio merge needed), but the format IDs themselves are just a
bare sequential index with no quality info in them, so quality selection
matches against each format's actual height instead — same approach as
YouTube's module, for a different underlying reason.

## No offline-channel VOD fallback, unlike Twitch/YouTube

yt-dlp only ships three Kick extractors — live, VOD-by-URL, and clips —
with nothing that can list a channel's VOD history.
`kick.com/<channel>/videos` isn't recognized as a listing page at all; it
silently falls through to the live-channel extractor's own regex (which
has no end-anchor) and just fails as "not live" again. Reimplementing
that listing against Kick's own undocumented API was deliberately
skipped rather than taking on a scraper yt-dlp itself doesn't support —
downloading an offline channel just reports it's offline instead of
offering an alternative.

## Cancelling a live download

Same recovery as Twitch — see
[GUI Guide § Cancelling mid-download](GUI-Guide#cancelling-mid-download).
Kick hands a live capture to `ffmpeg` as one process the same way Twitch
does, so cancelling recovers the file cleanly instead of leaving a `.part`
temp file behind.

## What you'll see for a link

Title, uploader, duration, views, upload date, live status, and the
available quality options.

## Cookies

There for subscriber-only VODs, following the same `session_token`-cookie
mechanism yt-dlp's own Kick extractor uses. See
[Cookies From Browser](Cookies-From-Browser) for how DownStream finds
these for you automatically.
