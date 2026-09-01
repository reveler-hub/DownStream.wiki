# Architecture

## Layout

- `DownStream-GUI.py` — double-click entry point at the repo root. Self-relaunches into
  `DownStream_Venv/`, then just calls `downstream.cli.main(["--gui"])`.
- `DownStream_Venv/` — created by Setup, not part of the repo itself. Every
  entry point auto-relaunches into this if it isn't already running there,
  so nothing needs manual activation.
- `downstream/` — core dispatcher.
  - `__main__.py` — the same self-relaunch-into-`DownStream_Venv/` logic
    as `DownStream-GUI.py`, for the `python -m downstream ...` entry point.
  - `registry.py` — the list of registered sites and URL matching, used
    by `server.py`'s job dispatch. DownStream is GUI-only from a
    terminal — there's no `info`/`download` command for a URL, on any
    site — so a site's own `main(argv)` isn't part of this contract; each
    site keeps one anyway (reachable by importing its `cli.py` directly),
    but nothing in this project calls it.
  - `cli.py` — parses `--remote`/`--gui` into `server.py`. That's the
    entire CLI; anything else prints a message pointing at `--gui`/
    `--remote` instead.
  - `server.py` — the `--remote`/`--gui` HTTP+JSON server, including the
    `/channels` auto-watch API and its background polling thread
    (`ChannelStore`, `_watch_loop`), and `/pick-folder`.
  - `gui.html` — the browser control panel `--gui` opens (and `--remote`
    also serves, unauthenticated, at `GET /`) — self-contained, no build
    step, templated with the instance's own token at request time.
  - `downstream-channels.json` — created next to wherever the server
    runs, the first time a channel is watched; not part of the repo
    itself.
- `Downloaders/` — one subpackage per supported site. Each exposes
  `matches(url) -> bool`, `get_video_info(url, ...)`, and
  `download_video(url, ..., progress_hook=..., cancel_event=...)` from
  its `__init__.py` — that's the entire contract `downstream/registry.py`
  and `server.py` rely on (each site also exposes `main(argv)`, its own
  `info`/`download` subcommands, but nothing in this project calls it —
  see `cli.py` above). `cancel_event` is a stdlib `threading.Event`;
  a site's `download_video` should check it periodically and stop (raising
  its own cancellation error) if it's set, so `--remote`'s cancel endpoint
  can actually interrupt a download in progress, not just stop polling it.
  Adding a new site means building a subpackage with that shape and adding
  it to `downstream/registry.py`'s `_SITE_MODULES`.
  - `Downloaders/twitch/urls.py` — regex-based classification of Twitch
    links into VOD / clip / channel / unknown.
  - `Downloaders/twitch/info.py` — wraps `yt-dlp` to fetch metadata for a
    validated link, without downloading media. Also detects DMCA-muted
    VOD segments, VOD chapters, and offline-channel fallback to the
    latest VOD.
  - `Downloaders/twitch/download.py` — wraps `yt-dlp` to actually
    download a validated link. Delegates to `hls.py` for `--chapter`.
  - `Downloaders/twitch/hls.py` — concurrent HLS segment fetching, used
    only for `--chapter` downloads (see `download.py`).
  - `Downloaders/twitch/cli.py` — Twitch's own `info`/`download`
    subcommands and flags; not reachable from a terminal in this project
    (see `downstream/cli.py` above), kept importable for scripting/manual
    use outside the app proper.
  - `Downloaders/youtube/urls.py` — regex-based classification of YouTube
    links into video / channel / unknown.
  - `Downloaders/youtube/info.py` — wraps `yt-dlp` to fetch metadata for a
    validated link, without downloading media. Also detects live/offline
    channel status (via the channel's `/live` URL) and the offline
    fallback to the latest upload.
  - `Downloaders/youtube/download.py` — wraps `yt-dlp` to actually
    download a validated link, turning on `--live-from-start` for
    anything currently live, and recovering what it can of a cancelled
    split video/audio download.
  - `Downloaders/youtube/_live_worker.py` — runs a live channel's
    `--live-from-start` capture as a real child process rather than
    yt-dlp's in-process API, so it can be killed outright even during the
    unboundedly-long extraction phase a continuous stream's walk-back can
    hit.
  - `Downloaders/youtube/cli.py` — YouTube's own `info`/`download`
    subcommands and flags; not reachable from a terminal in this project
    (see `downstream/cli.py` above), kept importable for scripting/manual
    use outside the app proper.
  - `Downloaders/kick/urls.py` — regex-based classification of Kick links
    into VOD / clip / channel / unknown.
  - `Downloaders/kick/info.py` — wraps `yt-dlp` to fetch metadata for a
    validated link, without downloading media.
  - `Downloaders/kick/download.py` — wraps `yt-dlp` to actually download a
    validated link.
  - `Downloaders/kick/cli.py` — Kick's own `info`/`download` subcommands
    and flags; not reachable from a terminal in this project (see
    `downstream/cli.py` above), kept importable for scripting/manual use
    outside the app proper.
  - `Downloaders/instagram/urls.py` — regex-based classification of
    Instagram links into post (covers `/p/`, `/reel/`, `/tv/` — yt-dlp
    resolves all three the same way) / story / unknown.
  - `Downloaders/instagram/info.py` — wraps `yt-dlp` to fetch metadata for
    a validated link, without downloading media.
  - `Downloaders/instagram/download.py` — wraps `yt-dlp` to actually
    download a validated link; a story link with no specific item id
    downloads every currently active item as one playlist-style call.
    Also where filenames get finalized — unlike every other site, a
    filename collision here gets a numbered `(2)`, `(3)`, ... counter
    instead of falling back to the internal video id (see
    [Instagram § Filenames](Instagram#filenames) on the wiki for why).
  - `Downloaders/instagram/cli.py` — Instagram's own `info`/`download`
    subcommands and flags; not reachable from a terminal in this project
    (see `downstream/cli.py` above), kept importable for scripting/manual
    use outside the app proper.
  - `Downloaders/instagram/PHOTO_SUPPORT.md` — research notes on what
    yt-dlp's Instagram extractor actually returns for a photo item, and
    what adding real photo support would take; not implemented.

## Ideas worth borrowing from ihabunek/twitch-dl

Their downloader (github.com/ihabunek/twitch-dl) is more mature than
yt-dlp's generic Twitch support. If/when yt-dlp's built-in download path
turns out too slow or limited, worth stealing these approaches:

- Rate-limiting the concurrent segment fetcher in `hls.py` (twitch-dl uses
  a token-bucket) — not needed yet, but worth having if `--chapter`
  downloads ever get hit with throttling.
- They query `gql.twitch.tv` directly with a raw GraphQL query and a
  `Client-ID: kd1unb4b3q4t58fwlpcbzcbnm76a8fp` header — same pattern used
  in `info.py`'s live-viewer-count fetch, just a different public client
  ID than the one we're using.
