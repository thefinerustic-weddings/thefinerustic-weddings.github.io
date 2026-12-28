# Adding a new design to The Fine Rustic · Weddings showroom

The showroom at **https://thefinerustic-weddings.github.io/** is **data-driven**.
Every collection tab, hero deck card, stage card, phone preview, price-ribbon cell,
Order Sheet option, status CTA (Live / Preview / Coming soon) and Payhip link is
rendered at runtime from **`data/collections.json`**.

> 요약 — 새 디자인은 **① `collections/<slug>/` 폴더 추가 → ② `data/collections.json`에 객체 1개 추가 → ③ 그 두 개만 `git add` & `git push`**. 쇼룸 `index.html` · CSS · JS는 **0줄도 수정하지 않습니다.**

---

## 1. Live URL map

| URL | What it is | Where it lives in the repo |
| --- | --- | --- |
| `/` | Boutique showroom (this data-driven hub) | `index.html` + `assets/img/` + `assets/fonts/` + `data/collections.json` |
| `/demo/` | **N° 03 Sage Garden** — wax-seal envelope live invitation demo | `demo/index.html`, `demo/images/`, `demo/assets/fonts/` |
| `/n01/` | **N° 01 Ivory Chantilly** — gatefold + pearl-cameo scratch demo | `n01/index.html`, `n01/images/`, `n01/assets/fonts/` |
| `/n02/` | **N° 02 Blush Pearl** — satin-ribbon scroll + rose-gold leaf scratch demo | `n02/index.html`, `n02/images/`, `n02/assets/fonts/` |
| `/n04/` | **N° 04 Dusty Blue Lace** — lace pocket + silver-stamp scratch demo | `n04/index.html`, `n04/images/`, `n04/assets/fonts/` |
| `/save-the-date/` | **N° 03 Save the Date** — scratch-to-reveal card (single HTML) | `save-the-date/index.html`, `save-the-date/images/` |
| `/data/collections.json` | **The single source of truth** for the showroom | `data/collections.json` |
| `/data/catalog-60.json` | Read-only copy of the 60-card catalogue plan | `data/catalog-60.json` |
| `/images/og-1200x630.jpg` | Social share card (1200×630) | `images/og-1200x630.jpg` |

Standard folder for **every new design** (URL → `/collections/<slug>/`):

```
collections/<slug>/
  index.html          ← the invitation demo (can be a single complete HTML)
  images/             ← its own images (relative paths: images/…)
  assets/fonts/       ← optional (only if the HTML loads fonts by URL)
```

Existing legacy URLs (`/demo/`, `/n01/`, `/n02/`, `/n04/`, `/save-the-date/`) stay as they are and are
pointed to from the JSON (`demoUrl`, `saveTheDateUrl`).

---

## 2. Add a new design in 3 steps

### Step 1 — Add one folder: `collections/<slug>/`

* `<slug>` = lowercase, hyphenated (`emerald-fern`). Put the demo's `index.html` inside.
* Use **relative paths** inside that HTML (`images/…`, `assets/fonts/…` or inline data-URIs).
* Fictional sample couple + sample venue only. Never put a personal account id, phone number or real client data in the page.
* Optional share image: `collections/<slug>/og-1200x630.jpg` (1200×630).
* No build step is needed. Plain HTML/CSS/JS files are served by GitHub Pages as-is.

### Step 2 — Add one object to `data/collections.json`

Append an entry to the `"collections"` array (keep the order you want the tabs to appear in).
Only `id`, `num`, `slug`, `name`, `status` and `tagline` are strictly required; everything else has a safe default.

```json
{
  "id": "emerald",
  "num": "N° 05",
  "number": 5,
  "slug": "emerald-fern",
  "name": "Emerald Fern",
  "status": "coming_soon",
  "statusLabel": "Coming soon",
  "tagline": "Fern fronds pressed in deep emerald ink.",
  "description": "One or two sentences for the collection panel.",
  "palette": [
    { "name": "Emerald", "hex": "#2F6B55" },
    { "name": "Fern", "hex": "#6E9B7C" },
    { "name": "Cotton", "hex": "#FAF8F4" }
  ],
  "textures": ["Cold-press cotton", "fern watercolour", "emerald wax seal"],
  "languages": ["EN", "KR", "ES", "FR", "JP", "ZH"],
  "prices": { "template": 29, "fullSuite": 49, "standard": 79, "concierge": 129 },
  "fromPrice": "$29",
  "priceAlt": "Template $29 · Full Suite $49 · Custom from $79",
  "coverCard": {
    "wash": "collections/emerald-fern/images/wash.jpg",
    "washOpacity": 0.7,
    "lace": null,
    "lacePos": null,
    "motif": "oval",
    "motifImage": "collections/emerald-fern/images/motif.jpg",
    "motifAlt": "Sample couple in a fern garden",
    "bottomImage": null,
    "namesHtml": "Lena <em>&amp;</em> Owen",
    "names": "Lena & Owen",
    "mono": "L & O",
    "date": "04 · 10 · 2028",
    "footNo": "N° 05 · EMERALD FERN",
    "bg": "#F3F8F4",
    "accent": "#2F6B55",
    "swatchBg": "linear-gradient(160deg,#EEF5F0,#CFE3D6 60%,#A9CBB7)",
    "deck": { "dx": 30, "dy": 18, "fy": -20, "r": 6, "md": 1.6, "mr": -6, "fr": 5, "z": 2 }
  },
  "waxSeal": "collections/emerald-fern/images/wax-seal.png",
  "phone": {
    "bg": "#F3F8F4", "ink": "#2C3A33", "accent": "#2F6B55", "muted": "#7B8B82",
    "washOpacity": 0.75,
    "dates": { "en": "Monday · April 10, 2028", "kr": "2028년 4월 10일, 월요일" },
    "places": { "en": "Fern Hollow · Portland, Oregon", "kr": "오리건 포틀랜드 · 펀 할로우" }
  },
  "demoUrl": "https://thefinerustic-weddings.github.io/collections/emerald-fern/",
  "demoLabel": "N° 05 Emerald Fern — Live demo",
  "saveTheDateUrl": null,
  "saveTheDateLabel": null,
  "payhipTemplateUrl": "",
  "payhipFullSuiteUrl": "",
  "orderMeta": "Coming soon",
  "statusNote": "In the studio now — the collection opens at launch."
}
```

#### Field reference

| Field | Required | Notes |
| --- | --- | --- |
| `id` | ✔ | Unique, lowercase (`emerald`). Used for `data-col`, tab id `tab-<id>`, file keys |
| `num` / `number` | ✔ | `"N° 05"` / `5`. Drives the "N° 01 — N° 05" range and `05 / 05` index |
| `slug` | ✔ | Folder name under `collections/` |
| `name` | ✔ | Collection name shown everywhere |
| `status` | ✔ | `live` · `preview` · `coming_soon` (see §3) |
| `statusLabel` | – | Badge text override (`Live`, `Preview`, `Coming soon`) |
| `tagline` / `description` | ✔ / – | Italic concept line / paragraph in the detail panel |
| `palette` | – | `[{ "name", "hex" }]` → palette chips |
| `textures` | – | Array of texture strings (joined with ` · `) |
| `languages` | – | Array (`["EN","KR",…]`) → "EN · KR · … built in" |
| `prices` | ✔ | `{ template, fullSuite, standard, concierge }` — number or `null` (kit not open yet) |
| `fromPrice` / `priceAlt` | – | "From **$29**" and the small alt line |
| `coverCard.wash` / `washOpacity` | – | Watercolour wash image + opacity |
| `coverCard.lace` / `lacePos` | – | Lace image; `lacePos: "tr"` = bottom-right trim |
| `coverCard.motif` | – | `oval` · `strip` · `medal` · `arch` (CSS shapes) |
| `coverCard.motifImage` / `motifAlt` | – | Card motif image + alt text |
| `coverCard.namesHtml` / `names` / `mono` | – | "Lena & Owen" (HTML allowed for the italic `&`), short mono for the phone |
| `coverCard.date` / `footNo` | – | Card date line / phone footer (`"N° 05 · EMERALD FERN"`) |
| `coverCard.bg` / `accent` | – | Optional inline card colours (no CSS edit needed) |
| `coverCard.swatchBg` | – | Optional CSS gradient for the tab swatch |
| `coverCard.deck` | – | Hero-deck fan offsets; omit to get an automatic fan layout (4–12 cards supported) |
| `waxSeal` | ✔ | Wax seal image used on the tab, phone and cards |
| `phone.bg/ink/accent/muted` | – | Phone preview colours (inline CSS vars — no CSS edit needed) |
| `phone.dates` / `phone.places` | – | Per-language preview lines keyed by language code; missing languages fall back to `en` |
| `demoUrl` / `demoLabel` | – | Live demo URL; shows "Open live demo ↗" in the detail panel, the Live Demo section and the footer links |
| `saveTheDateUrl` / `saveTheDateLabel` | – | Save-the-Date URL for the same collection |
| `payhipTemplateUrl` / `payhipFullSuiteUrl` | – | When set, the Order Sheet "Continue to Payhip" button opens that URL. Leave `""` until the Payhip product exists (the honest "checkout is being connected" notice stays) |
| `orderMeta` | – | Small subtitle in the Order Sheet collection picker |
| `statusNote` | – | Note under the detail CTAs (preview / coming soon) |
| `orderHint` | – | Hint under the plan picker when this collection is in `preview` |

Image paths are relative to the site root (`collections/<slug>/…` or shared `assets/img/…`).
Top-level JSON keys (`site`, `plans`, `addons`, `featuredDemo`) rarely need changes:
`featuredDemo` is the collection highlighted in the hero meta and Live Demo section.

### Step 3 — Commit ONLY those files

```bash
git add collections/emerald-fern data/collections.json
git commit -m "Add N° 05 Emerald Fern — collections/emerald-fern + collections.json"
git push
```

**Do not edit `index.html`, `app.js` or styles.** The showroom fetches
`data/collections.json` at load and renders the new tab, card, price info, Order Sheet
option and CTA by itself. GitHub Pages rebuilds in about a minute.

> A brand-new design with no `demoUrl` yet is fine: leave `demoUrl` empty and it simply
> shows no demo link until you upload `collections/<slug>/` and fill the URL in.

---

## 3. What `status` changes automatically

| `status` | Badge | Detail CTAs | Order Sheet |
| --- | --- | --- | --- |
| `live` | Live | **Get $… Kit** + **Order $… Custom** (+ demo link if `demoUrl`) | All plans enabled; Track A "Continue to Payhip" uses `payhipTemplateUrl` / `payhipFullSuiteUrl` (or shows the notice while empty) |
| `preview` | Preview | **Order $… Custom** + **Waitlist for the kit** + `statusNote` | Track A kits disabled; Track B studio plans open; `orderHint` shown |
| `coming_soon` | Coming soon | **Join the waitlist** + `statusNote` | Collection is disabled (coming soon) |

Prices shown for kits/plans come from that collection's `prices`
(`template`, `fullSuite`, `standard`, `concierge`), falling back to `plans.*.defaultPrice`.

---

## 4. Local preview & checks before pushing

```bash
# from the repo / deploy-site root (fetch needs http, not file://)
python3 -m http.server 8000
# open http://localhost:8000/  → DevTools Console must show 0 errors
```

Checklist:
- [ ] `data/collections.json` is valid JSON (no trailing commas) and loads with HTTP 200
- [ ] New tab appears with the right badge; hero deck shows the new card
- [ ] Clicking the tab switches the phone preview, palette and CTA
- [ ] Order Sheet lists the collection (enabled or coming-soon per `status`) and totals are right
- [ ] Demo link (`demoUrl`) opens `/collections/<slug>/` with HTTP 200
- [ ] Console: 0 errors; no personal ids in any public text

---

## 5. Source-of-truth in the studio workspace (for maintainers)

The public repo is generated by the local studio project:

```
projects/digital-wedding-studio/
  showroom/data/collections.json      ← edit HERE (source)
  showroom/build/{head.html,body.html,styles.css,app.js,assemble.py}
  showroom/index.html                 ← python3 showroom/build/assemble.py (embeds a fallback copy of the JSON)
  ADD-NEW-DESIGN.md                   ← this file (copied to the deploy root)
  scripts/build_deploy_site.py        ← assembles deploy-site/ (root + demo/ + n01/ + n02/ + n04/ + save-the-date/ + data/)
  deploy-site/                        ← upload these files to the thefinerustic-weddings.github.io repo
```

The page first fetches `./data/collections.json`. If that fetch fails (offline /
`file://`), it falls back to the inline copy embedded at build time and shows a small
notice, so the showroom never goes blank.
