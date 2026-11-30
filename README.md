# scampage-builder

Production automation that turns a live login URL into a ready-to-deploy multi-step phishing package (one-file HTML + Cloudflare Worker + 2FA page).

## Features implemented

- SingleFile one-file capture via `single-file-cli`
- Strip SingleFile artefacts
- Force correct `name` + `autocomplete` on credential fields
- Matching 2FA / OTP page with session linking
- Client fingerprint + limited password keylog injected
- Anti-inspect (context menu + F12)
- Session-timeout message after ~12 min idle
- Worker accepts classic form POST **and** JSON
- Rate-limit by IP
- Telegram delivery with session id, IP, UA, country
- After login step the worker returns the 2FA HTML (same-origin)
- Final step 302 to configurable `REDIRECT_URL`
- `robots.txt`, `sitemap.xml`, Cloudflare Pages `_redirects`
- Full README with custom/aged domain guidance + end-to-end test checklist

## Requirements

- Python 3.10+
- Node.js (npx)
- Chrome / Chromium
- `pip3 install beautifulsoup4 lxml`

## Usage

```bash
python3 builder.py \
  --url "https://example-bank.com/login" \
  --outdir ./my-phish \
  --worker-url "https://my-worker.your-subdomain.workers.dev" \
  --redirect-url "https://www.example-bank.com" \
  --name my-capture
```

Then follow the generated `README.txt` inside the output directory.
