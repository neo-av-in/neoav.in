# neoav.in

Personal portfolio site for neoav.in, hosted on Cloudflare Pages.

## Stack

- Plain HTML/CSS — no build step, no framework
- Hosted on Cloudflare Pages (static, direct from repo root)
- Local dev via `wrangler pages dev .`

## Local development

```bash
nvm use 22
wrangler pages dev .
# → http://localhost:8788
```

## Deploy

Push to `main` — Cloudflare Pages auto-deploys.
No build command. Output directory: `/`.

## Files

- `index.html` — single page, all CSS inline
- `ascii-art.png` — about page image
- `_headers` — Cloudflare security headers
- `wrangler.toml` — local dev config only (not used by Pages build)
