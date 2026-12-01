# kindle-sender

Replicates Instapaper's paywalled "Send to Kindle" feature. Fetches saved unread articles from Instapaper, builds a single EPUB digest, and delivers it to a Kindle via macOS Mail.app.

## What it does

1. Authenticates with Instapaper API v2 using a personal access token (bearer token)
2. Fetches the whole unread list (paginated), shows the count, asks how many and latest vs oldest, then fetches the chosen articles' parsed HTML
3. Downloads and embeds all images into the EPUB
4. Builds a single EPUB digest (each chapter headed by title and an author · domain · N min read line) and emails it to the Kindle via Mail.app

After reading on Kindle, archive articles manually in Instapaper.

## Files

- `send.py` — the entire script, single file
- `.env` — secrets and config (gitignored)
- `.env.example` — template with all required keys
- `requirements.txt` — Python dependencies

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Fill in `.env` (copy from `.env.example`):
- `INSTAPAPER_TOKEN` — instapaper.com/developers/applications → your app → Generate access token. Use only this generated token. The old API v1 `oauth_token` (from the `.instapaper_token` cache) stopped working as of 2026-12-02. The token is shown once, and regenerating revokes the previous one immediately, so paste it into `.env` right away. The other values on the app page (consumer key/secret) are not tokens and aren't used.
- `KINDLE_EMAIL` — your `@kindle.com` address from amazon.com/myk
- `MAIL_FROM` — the address Mail.app sends from (required if you have multiple accounts — Amazon silently drops mail from unapproved addresses)

Add `MAIL_FROM` to Amazon's approved senders list at amazon.com/myk → Preferences → Personal Document Settings.

## Usage

```bash
python3 send.py                          # prompts: count (default 10), then latest/oldest (default oldest)
python3 send.py --count 5 --order latest # skip prompts
python3 send.py --dry-run                # build EPUB locally, don't send
```

Dry run writes `Instapaper-ReadLater-YYYY-MM-DD-XXXXXX.epub` to the project directory.

## Known limitations

- **Local sort.** The API has no sort parameter. The script pages through the whole unread list (`section=home`, 500 per page, until `total`) and sorts by save time (`time`) locally.
- **No dedup across runs.** Running twice sends the same articles twice. Archive manually in Instapaper after reading.
- **Mail.app must be running.** Script exits once Mail.app queues the message — stuck Outbox is silent.
- **Image quality.** Images render as grayscale halftones on e-ink. Non-JPEG/PNG formats (webp, avif, bmp, tiff) are converted to JPEG via Pillow before embedding; SVGs are skipped silently. Some CDN-hosted images are skipped (logged as `[img-skip]`). If images still don't appear on Kindle after conversion, the next step would be pre-converting the EPUB to AZW3 locally via Calibre before sending.
- **No retry on transient errors.** If Instapaper returns a 5xx or a network error during a run, the affected article is skipped and logged. Rerun the script to retry.
- **Personal use only.** Since 2026-09-30, `/api/2/bookmarks/{id}/parse` works without an Instaparser key only when the authenticated user is the account that registered the app. The app must stay linked to your account (it shows under Your Apps); otherwise parse returns 403.

## Troubleshooting

- **"Instapaper token invalid" (HTTP 401).** Instapaper doesn't recognize the token: it's missing, unknown, or revoked. A fake token returns the same 401, so the response can't tell you which. A suspended or unapproved app returns 403, not 401. On 2026-12-02 this happened because `.env` still held the old v1 `oauth_token`, which had stopped working, and generating a new token also revokes the old one. Fix: Your Apps → app → Generate access token, put it on the `INSTAPAPER_TOKEN=` line, save. To check a token without running the script: `curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $TOKEN" 'https://www.instapaper.com/api/2/bookmarks?section=home&limit=1'` (200 = good). `INSTAPAPER_CONSUMER_KEY/SECRET/USERNAME/PASSWORD` in old `.env` files are v1 leftovers; the script ignores them.

- **`ModuleNotFoundError: No module named 'requests'`.** Either the venv isn't activated, or a Homebrew Python upgrade removed the version `.venv` was built on. In the second case `.venv/bin/python` is a dangling symlink, so `python3` falls through to Homebrew's interpreter even with the venv activated. Fix: `rm -rf .venv`, then rerun Setup.
- **"Send failed:" with no message + macOS "Python quit unexpectedly" (fixed).** On macOS 27, `subprocess` launching `osascript` via `fork()` segfaulted in the child (`crashed on child side of fork pre-exec` in `~/Library/Logs/DiagnosticReports/Python-*.ips`), because Network.framework threads from the earlier HTTP/image downloads don't survive fork. Fix: `send_email` calls `/usr/bin/osascript` by absolute path with `close_fds=False`, which makes Python use `posix_spawn` (no fork). Don't revert either detail — both are required for the spawn path. A crash of this kind now reports `osascript killed by signal N`.
