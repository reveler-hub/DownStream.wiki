# Remote API (`--remote`)

```
python3 -m downstream --remote [--host HOST] [--port PORT] [--token TOKEN] [--watch-interval SECONDS]
```

Starts the same small stdlib-only HTTP+JSON server (`downstream/server.py`,
no new dependency) the GUI itself runs on, but bound to every interface by
default and without opening a browser — meant for running headless on a
NAS/SBC, controlled from a GUI (or `curl`, or anything else) on another
machine, the way the GUI's Remote tab does. `--host`/`--port` default to
`0.0.0.0`/`8420`; `--token` defaults to a random one printed at startup.
Every request needs `Authorization: Bearer <token>`.

Startup failures print a traceback to the terminal exactly as they always
would, and are also appended to `DownStream-server-error.log` in the
current directory — since this is often run headless (`nohup`'d over SSH,
etc.) where the terminal that would've shown the error is long gone by the
time anyone checks on it.

## Jobs

```
POST /jobs   {"url": "...", "action": "info"|"download", "options": {...}}
             -> {"job_id": "..."}
GET  /jobs   -> {"jobs": [...]}  -- every download job this server has
             seen ("info" probe jobs, used only for the GUI's live URL
             preview, are excluded)
GET  /jobs/<job_id>
             -> {"status": "running"|"done"|"error"|"cancelled", "progress": {...}, "result": {...}}
POST /jobs/<job_id>/cancel
             -> the job, unchanged if it had already finished
```

`options` is passed straight through as keyword arguments to the matched
site's `get_video_info`/`download_video` — this server doesn't know or
care what any site's specific options are, so e.g. Twitch's `options` can
include `quality`, `chapter`, `output_dir`, `cookies`,
`concurrent_fragments`, while Instagram's has no `quality`/`chapter`/
`concurrent_fragments` at all; any option a given site's function doesn't
accept is silently dropped rather than raising. Downloads run in a
background thread per job; poll `GET /jobs/<job_id>` for live progress
(byte/percent for a normal download, segment count then `encoding` for
`--chapter`) until `status` is `done`, `error`, or `cancelled`.

`POST /jobs/<job_id>/cancel` stops a running download: it sets a
cancellation flag the download checks between fragments (regular
downloads) or segments (`--chapter`), which yt-dlp/`hls.py` pick up and
abort from — not just something that stops the server from tracking it.
Only meaningful for `download` jobs still `running`; cancelling a finished
job, or one that was never a download, just returns its current state
unchanged. `info` jobs aren't cancellable (they're quick metadata-only
lookups with nothing worth interrupting). A cancelled job's `result` may
still carry a `path` if any real footage was salvaged — see
[GUI Guide § Cancelling mid-download](GUI-Guide#cancelling-mid-download).

## Channels (auto-watch)

```
POST /channels   {"url": ..., "auto_download": true, "options": {...}}
                  -> the new channel
GET  /channels    -> {"channels": [...]}
POST /channels/<channel_id>   {"auto_download": ...} and/or {"options": ...}
                  -> the updated channel
DELETE /channels/<channel_id> -> stops watching it (an in-progress
                  download it already triggered is left to finish, not
                  cut off)
```

See [Auto Watch](Auto-Watch) for what this actually does and how the
watch loop behaves.

## Folder picker

```
POST /pick-folder   {"initial_dir": "..." | null}
                     -> {"path": "..." | null}
```

Opens a native OS folder-picker dialog *on this server's own machine* and
returns the chosen absolute path, or `null` if the user cancelled the
dialog. Only meaningful when the server and the person picking a folder
are on the same machine — see [GUI Guide § New Job](GUI-Guide#new-job).
Fails with a `501` and a clear message if there's no display to show a
dialog on (a headless box) or `tkinter` isn't installed.
