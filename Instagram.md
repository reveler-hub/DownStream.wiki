# Instagram (`Downloaders/instagram/`)

Accepts post/reel/IGTV links (`instagram.com/p/<id>`, `/reel/<id>`,
`/tv/<id>`) and story links (`instagram.com/stories/<user>` for the
whole active tray, or `/stories/<user>/<id>` for one specific item).
Invalid or unrecognized links are rejected before any network call.

A story tray link (no specific item id — what you get pasting a story's
link when there's no per-item "copy link" option) downloads every
*currently active* item at once, not just the first. A link with a
specific item id downloads just that one.

## Video only — not photos

yt-dlp's Instagram extractor doesn't support photos at all: a pure photo
post fails with "There is no video in this post," and a photo item mixed
into a carousel post or a story tray is silently dropped from the result
before it ever reaches DownStream — no warning, no error, it's just not
there. Confirmed directly against a real story tray with 3 active items
(1 video, 2 photos): DownStream only ever saw the 1 video. A photo-only
post, or an all-photo story tray, raises a clear error instead of
producing nothing.

## Cookies are required for almost everything

Unlike Twitch/Kick (cookies only unlock sub-only content) or even YouTube
(metadata works without cookies, only the actual download needs them),
Instagram can login-wall a plain public post's metadata lookup too — not
reliably, but often enough that cookies matter from the very first probe,
not just the download. Stories specifically have no public path at all;
they always need a logged-in session. See
[Cookies From Browser](Cookies-From-Browser) for how DownStream finds
these for you automatically.

## Filenames

Unlike every other site, DownStream doesn't use the video's own title for
the filename by default — Instagram synthesizes a "Video by `<user>`"/
"Post by `<user>`" title whenever a post or story item has no real one of
its own (most reels and story items get exactly that), so the saved
filename is just the uploader's name instead. A genuine title (IGTV, or a
post Instagram *did* give a real one) is used when there is one.

Because most of an uploader's reels/stories end up wanting the exact same
computed filename, a collision doesn't fall back to keeping the internal
video id the way every other site's does (see
[GUI Guide § Filenames](GUI-Guide#filenames)) — it gets a plain, readable
`(2)`, `(3)`, ... counter instead, so a folder of someone's downloads
doesn't fill up with unreadable id-suffixed names.

## Cancelling mid-download

Every Instagram download goes through yt-dlp's own regular fragment
downloader — nothing here hands off to an external `ffmpeg` process the
way Twitch's/Kick's live channel captures do — so there's no salvage
story to tell: a cancelled item's leftover `.part` file is left as-is,
same as a cancelled Twitch/Kick VOD or clip download (only their live
channel case recovers a file on cancel).

## Auto Watch doesn't apply here

There's no channel/live concept on Instagram the way Twitch/YouTube/Kick
have one — a post or story either exists right now or it doesn't, there's
nothing continuous to watch for. The GUI hides the Auto Watch checkbox
entirely for an Instagram link rather than offering something that would
just silently never trigger. See [Auto Watch](Auto-Watch).

## What you'll see for a link

Title, uploader, and duration. Instagram's metadata is thinner than the
other sites' — no live status, view count, or quality list, since a post/
reel is one fixed file, not something with selectable renditions the way
a Twitch VOD or YouTube video has.
