# YouTube (`Downloaders/youtube/`)

Accepts video links (`youtube.com/watch?v=...`, `youtu.be/...`,
`/shorts/...`, `/live/...`) and channel links (`youtube.com/@handle`,
`/channel/UC...`, `/c/...`, `/user/...`, checks the channel's `/live` URL
— YouTube's own always-current redirect to whatever's live there, if
anything). Invalid or unrecognized links are rejected before any network
call. If a channel link isn't currently live, downloading offers to grab
their most recent upload instead — same UX as Twitch's offline-channel
fallback.

## Cookies are close to required, not an edge case

Unlike Twitch (where cookies only matter for sub-only VODs), current
YouTube returns `HTTP 403 Forbidden` on the actual media fetch without a
real logged-in session — metadata-only lookups (title, live status, etc.)
work fine with no cookies at all, but the actual download needs a real,
logged-in browser session to get past the 403. This isn't a DownStream
bug; it's current YouTube's own anti-bot posture. See
[Cookies From Browser](Cookies-From-Browser) for how DownStream finds
these for you automatically.

## Live downloads capture from the actual start of the broadcast

Unlike Twitch — where a live download can only ever start from the moment
you hit "go," with no way to backfill what already aired — YouTube lets
DownStream reconstruct the recording from the beginning even if you start
the download well after the stream began. This turns on automatically
for any link that resolves to something currently live. One consequence:
for a long-running, continuous 24/7 stream, the initial extraction
(walking the recording back to its actual start) can take a while —
sometimes a minute or more — with no progress shown until it actually
starts fetching data.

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
fallback. `.mkv` doesn't always win — yt-dlp's own container-compatibility
logic sometimes picks `.mp4` for an h264+aac merge instead, since that
combination is natively mp4-compatible. That's a yt-dlp decision, not a
DownStream bug — the reported path always reflects the real file on disk
regardless of which container was chosen.

## What you'll see for a link

Title, uploader, duration, views, upload date, live status, and the
available quality options. Quality labels are heights (`480p`, `1080p`)
rather than Twitch's raw format IDs, since YouTube's own format IDs are
opaque itags with no quality info encoded in them.
