# citmark-previews

CitMark demo previews. Moved from `previews/` in osmond520-stack/citmark-site
per Issue #167 item 2 (2026-11-28).

- Served at https://previews.citmark.com (GitHub Pages, custom domain).
- Every HTML page carries `<meta name="robots" content="noindex">` and the
  host sends `X-Robots-Tag: noindex`; `robots.txt` disallows all; nothing
  here is in any sitemap.
- Same-path layout: `previews/<file>` here == `citmark.com/previews/<file>`
  before the move; old links 301 to the same path on this host.
- Files are demo archives as delivered; only the noindex meta and the
  same-site link host (rewritten to https://citmark.com) were changed.
