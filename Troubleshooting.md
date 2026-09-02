# Troubleshooting

The Jobs page shows what went wrong in plain text (see
[GUI Guide § Download — Error](GUI-Guide)) — that error is almost always
one of the two categories below: a site login-walling you, or a missing
external dependency. This page covers both, plus how to tell them apart.

## Cookie / login walls

**Symptom:** a job fails immediately with something like "Sign in to
confirm you're not a bot" (YouTube), "login required" (Instagram), or a
sub-only VOD/clip fails on Twitch/Kick while a public one from the same
channel works fine.

Whether cookies are needed at all, and how often, differs a lot by site
— see each site's own page for specifics:

- **[YouTube](YouTube)** — metadata/probing generally works without
  cookies; the actual download often needs them.
- **[Instagram](Instagram)** — cookies matter from the very first probe,
  not just the download; stories always need a logged-in session, no
  public path exists for them at all.
- **[Twitch](Twitch)** / **[Kick](Kick)** — cookies are only needed to
  unlock sub-only VODs/clips; public content works with no cookies.

DownStream handles cookies by reading them straight out of a browser
that's already installed and logged in — see
**[Cookies From Browser](Cookies-From-Browser)** for how the GUI
auto-detects this, why it can't for a headless `--remote` box, and how
to supply a cookies.txt file instead in that case.

If a job fails with a login-wall error even though you *are* logged in
to the site in your browser, the most common cause is the GUI picking
the wrong browser/profile to read cookies from — see
[Cookies From Browser § The GUI auto-detects this for you](Cookies-From-Browser)
for how that guess is made, and use the manual **Cookies file** field to
sidestep it entirely.

## Missing `deno`, `ffmpeg`, or `curl_cffi`

These three are per-site external dependencies, not part of DownStream
itself — see the [README setup section](https://github.com/reveler-hub/DownStream#setup)
for why each one is needed. If one isn't installed (or isn't on `PATH`),
the site(s) that depend on it fail every job with an error surfaced from
`yt-dlp` or the JS runtime, not a DownStream-specific message — so it can
look like a generic crash rather than "you're missing a dependency."

| Missing | Breaks | Fixed by |
|---|---|---|
| `deno` | YouTube only (signature/PO-token challenges) | Install [deno](https://deno.com) and confirm it's on `PATH` — a plain `deno --version` in a new terminal is the quickest check. Not a pip package; a separate install. |
| `ffmpeg` | Twitch live captures, Kick live captures, YouTube video+audio merges | Install `ffmpeg` for your OS and confirm it's on `PATH` (`ffmpeg -version`). Not a pip package; a separate install. Instagram is unaffected — it never shells out to `ffmpeg` (see [Instagram § Cancelling mid-download](Instagram)). |
| `curl_cffi` | Kick only (Cloudflare TLS impersonation) | This one *is* a pip package, from `requirements.txt` — reinstall with `DownStream_Venv/bin/pip install -r requirements.txt` (Windows: `DownStream_Venv\Scripts\pip install -r requirements.txt`). Usually means the initial `pip install` step from [Setup](https://github.com/reveler-hub/DownStream#setup) didn't fully complete. |

If you're not sure whether a failure is dependency-related or something
else, the fastest check is whether it's failing for *every* link on that
one site (dependency) versus just one specific link (probably a
site-side issue with that video/post, or a cookie/login-wall problem
above).

## Still stuck

Check [Architecture](Architecture) for the module layout if you're
trying to narrow down where in the code a failure is coming from, or
open an issue on the [repo](https://github.com/reveler-hub/DownStream).
