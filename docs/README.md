# nl2sql-mini website

Static HTML for **https://nl2sql-mini.kreston8.xyz/** — the project page linked from
[kreston8.xyz](https://kreston8.xyz) (`/projects/nl2sql-mini/`).

## Files

```text
docs/
  index.html          English page
  zh/index.html       Chinese page
  CNAME               custom domain written by GitHub Pages
  assets/
    site.css          one stylesheet for both pages
    icon.svg          project mark: a database cylinder with a ">" prompt caret
    og.jpg            social preview (1200 x 630)
    shot-ui.jpg       real screenshot of web.py running at localhost:7860
```

There is no build step and no dependency: `docs/` is uploaded to GitHub Pages as-is by
`.github/workflows/pages.yml` on every push that touches `docs/**`.

Everything is relative (`assets/site.css`, `../assets/icon.svg`), so the same files also work
at `https://kreston8.github.io/nl2sql-mini/` before the custom domain resolves.

## Custom domain (Cloudflare)

One DNS record in Cloudflare for `kreston8.xyz`:

| Type | Name | Target | Proxy |
|---|---|---|---|
| `CNAME` | `nl2sql-mini` | `kreston8.github.io` | **DNS only** |

Why DNS only: GitHub Pages terminates TLS for the custom domain itself. A proxied (orange cloud)
record hides the GitHub Pages host and the certificate cannot be issued until the proxy is off.
This is the same record type `xiaoldao.kreston8.xyz` already uses.

After the record exists:

1. Repository → Settings → Pages → **Source: GitHub Actions**.
2. The workflow deploys and Pages verifies the domain.
3. Settings → Pages → **Enforce HTTPS** turns on once the certificate is ready (usually minutes).

No extra cost: the subdomain is inside the domain you already own, DNS is part of Cloudflare's
free tier, and GitHub Pages is free for a public repository.

## Editing

- Text: edit the two `index.html` files. Both pages carry the same sections in the same order.
- Look: edit `assets/site.css`. Colours are the project's own: teal for the database cylinder,
  violet for SQL keywords, amber for strings and the prompt caret.
- Screenshot: replace `assets/shot-ui.jpg` and keep the name; the page does not need editing.
  Taken from `python web.py` in the repository root; the question box holds one of the seven
  example questions, and no query was submitted because no API key was set on the machine that
  took it.
- Social image: replace `assets/og.jpg` (1200 x 630).
- Panels tagged **schematic** (`示意`) show what a model is expected to answer. They are labelled
  as such on purpose — do not present them as a live completion.

## If you later prefer /projects/nl2sql-mini/ on the main site

Subdomain and subpath cost the same and look alike; the difference is who deploys. The main site
already has a project detail page at `kreston8.xyz/projects/nl2sql-mini/` (generated from
`PROJECTS` in `my-blog/src/consts.ts`). To serve these files under that path instead, the
`my-blog` build has to copy `docs/` into its `dist/projects/nl2sql-mini/` before
`wrangler deploy`; only the `canonical` / `og:url` links here would need changing.
