# The Fine Rustic · Weddings — GitHub Pages site

Public site for **The Fine Rustic · Weddings** (digital stationery house).
Deployed `$0` on GitHub Pages: <https://thefinerustic-weddings.github.io/>

## Pages

| URL | What it is |
| --- | --- |
| `/` | Boutique showroom — data-driven hub (collections, prices, live demo, Order Sheet) |
| `/demo/` | **N° 03 Sage Garden** — wax-seal envelope live invitation demo |
| `/n01/` | **N° 01 Ivory Chantilly** — gatefold + pearl-cameo scratch demo |
| `/n02/` | **N° 02 Blush Pearl** — satin-ribbon scroll + rose-gold leaf scratch demo |
| `/n04/` | **N° 04 Dusty Blue Lace** — lace pocket + silver-stamp scratch demo |
| `/n05/` | **N° 05 Velvet Burgundy** — velvet gatefold + gold rose seal + gold-foil scratch demo |
| `/save-the-date/` | **N° 03 Save the Date** — scratch-to-reveal card (single HTML) |
| `/data/collections.json` | Showroom data index — **edit this to add a design** |
| `/data/catalog-60.json` | Read-only copy of the 60-card catalogue plan |
| `/images/og-1200x630.jpg` | Social share card (1200×630) |
| `/collections/<slug>/` | Standard folder for every **new** design |

## Adding a new design (no showroom code edits)

1. Add a folder `collections/<slug>/` with its `index.html` + `images/`
2. Add one object to `data/collections.json`
3. `git add collections/<slug> data/collections.json && git commit && git push`

Full guide and the JSON field reference: [`ADD-NEW-DESIGN.md`](ADD-NEW-DESIGN.md)

## Notes

- Plain static files (`.nojekyll`), all asset paths relative so the site works on `github.io` and any future custom domain.
- Sample couples and venues are fictional. Public contact: thefinerustic@gmail.com.
- Share cards (`og:image`) use the live `github.io` URLs until the custom domain is connected.
