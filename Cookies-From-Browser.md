# Cookies From Browser

This page mostly describes YouTube's cookie requirement, but the same
mechanism is what Instagram needs too — more so, in fact: Instagram can
login-wall even a plain public post's metadata lookup, not just the
actual download, and stories have no public path at all. See
[Instagram](Instagram) for specifics.

Instead of exporting a cookies.txt file by hand, DownStream can read
cookies directly out of a browser that's already installed and logged in
— the GUI does this automatically (see below); on the API side (used by
both the GUI itself and `--remote`), a browser is identified with the
same `BROWSER[+KEYRING][:PROFILE][::CONTAINER]` syntax yt-dlp's own
`--cookies-from-browser` uses (chrome/chromium/edge/firefox/safari/brave/
opera/vivaldi/whale, optionally `+KEYRING` for Linux Chromium decryption,
`:PROFILE` for a specific browser profile, `::CONTAINER` for a specific
Firefox container) — parsed with yt-dlp's own regex for it rather than
reimplemented from scratch, so anything valid there is valid here.

One thing to know if the browser is Chromium-based and actively running:
yt-dlp copies the cookie database before reading it, so this generally
works fine even with the browser open, but decryption on Windows can be
less reliable than on Linux/Mac for Chromium browsers specifically — if it
gives you trouble there, the upload option below is the fallback.

## The GUI auto-detects this for you

The New Job form doesn't ask you to pick a browser — it detects every
supported browser installed on the target machine and picks whichever one
looks most recently actually signed into (the one whose cookie database
was touched most recently), on the theory that's the one you're actually
logged into. If the URL you've typed has already been probed
successfully, the GUI uses whichever browser that probe *actually*
verified works for that specific link, instead of the generic
recency-based guess — the two can genuinely disagree (a browser being
"most recently used" doesn't guarantee it's logged into the site you're
downloading from).

## Important limitation: this reads from whichever machine runs the download

For the GUI's **This Computer** tab, that's your own machine, so it's
exactly the fix for YouTube's cookie requirement. But for **Remote**
pointed at a headless NAS/SBC, "cookies from browser" tries to read a
browser installed *on the NAS* — which normally doesn't have one at all,
so it just fails.

## Getting a cookies file locally

That's what the GUI's **"Cookies file"** field (shown when no browser was
auto-detected on the target) is for, and why it's a real file picker
rather than a text path: selecting a file there reads its content in
*your* browser and uploads it with the job itself, rather than pointing
at a path that would need to already exist on the target machine. The
server receiving it writes that content to a real temporary file —
permissions locked to owner-only, since it's session credential material
— uses it for the download, and deletes it once the job finishes either
way.

To get that file in the first place: export a cookies.txt from your own
already-logged-in browser using a cookie-export extension (the
Netscape/Mozilla cookies.txt format is standard — the same one yt-dlp,
curl, and most download tools expect). Search your browser's extension
store for **"Get cookies.txt LOCALLY"** (Chrome/Edge/Brave) or
**"cookies.txt"** (Firefox) — both are widely used specifically for this,
including by yt-dlp's own userbase. Open the site you want cookies for,
click the extension, export.

Once you have the file, the NAS/`--remote` workflow is: export it from
your own browser once, then in the GUI's Remote tab, pick that file for
every job — it travels over the same authenticated `/jobs` request, never
touches the NAS's disk longer than the job takes.

One caveat worth being deliberate about: this transmits real session
credentials over the `/jobs` HTTP request, which is plain HTTP by default
(not HTTPS) — fine on a trusted home LAN (the NAS/SBC scenario this is
built for), but worth keeping in mind before using `--remote` across
anything less trusted.
