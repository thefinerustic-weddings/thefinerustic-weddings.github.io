# The Fine Rustic · Weddings — GitHub Pages deploy bundle

Static, single-page site for **The Fine Rustic · Weddings** (Invitation N° 03 — Heirloom Couture).
Deployed `$0` on GitHub Pages: `https://thefinerustic-weddings.github.io/` → custom domain `https://weddings.thefinerustic.com/`.

```
index.html              single-file invitation (all CSS + JS inline)
images/                 original generated artwork + og-1200x630.jpg share card
assets/fonts/           self-hosted OFL webfonts (Cormorant Garamond, Jost, Gowun Batang, Noto Serif JP/SC)
CNAME                   weddings.thefinerustic.com   (activate only after the DNS record exists)
.nojekyll               serve files as-is (skip Jekyll)
```

- All asset paths are relative (`images/…`, `assets/fonts/…`), so the site works at both the `github.io` URL and the custom domain.
- Fictional couple (`Clara & Daniel · June 14, 2027 · Sonoma`). Public contact: thefinerustic@gmail.com.
- `og-1200x630.jpg` is linked from `index.html` as `og:image` / `twitter:image` (absolute URL on `weddings.thefinerustic.com`).
