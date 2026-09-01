# Auto Watch

Watch a channel once and leave it running — no need to come back and
click anything each time it goes live.

## In the GUI

There's no separate "watched channels" page — add a watch straight from
**New Job**: paste the channel's URL, check **Auto Watch**, and submit
(the button relabels to **Watch** while the box is checked, since this
registers a standing watch instead of downloading once). It only makes
sense for channel links — Twitch, YouTube, and Kick only; Instagram has
no channel/live concept at all, so the GUI hides the Auto Watch checkbox
entirely for an Instagram link rather than offering something that would
just silently never trigger.

Every watched channel then shows up on the **Jobs** page, in that site's
column, as a **Watching — `<status>`** card (checking / offline / live /
downloading / error) sitting above any real download jobs for that site
— with an **Auto** toggle and a **Stop** button right on the card. The
moment it goes live, a real download job appears right below it, exactly
like one you'd submitted yourself — same Cancel button, same
cancelled-download recovery, same everything. See the
[GUI Guide](GUI-Guide) for the full Jobs page rundown.

## The API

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

A background thread polls every channel with `auto_download` on — same
`get_video_info` every other lookup uses, no cookies passed for that
check specifically, since live/offline status has been checkable
anonymously on every site tested so far. `--watch-interval SECONDS`
(default 90, on both `--remote` and `--gui`) controls how often; a fresh
launch checks immediately rather than waiting out the first interval, but
a channel added between cycles just waits for the next one. The moment a
channel flips to live, it creates a job through the exact same
`JobStore`/`_run_job` path `POST /jobs` itself uses — an auto-triggered
download shows up in the normal Jobs list like any other, no separate
pipeline to know about, and can be cancelled from there like any other
live download too (with the same file-recovery behavior on cancel).

## Persistence

Channel *config* (url, `auto_download`, `options`) is saved to
`downstream-channels.json` next to wherever the server runs, so watched
channels survive a restart; live status (checking/offline/live/
downloading/error) is not persisted and starts fresh every time. If a
channel's cookies come from an uploaded file (the same "Cookies file"
picker as a one-shot job), that raw cookies.txt content **is** written to
that JSON file in plaintext — unlike a one-shot job, where it only ever
touches a temp file deleted right after. Worth knowing before watching a
subscriber-only channel from a shared machine.
