# Jaya Uni'ang Website — Expanded Multi-Page Site

Complete static website for Jaya Uni'ang Sdn. Bhd. Built in the burgundy/saffron editorial design direction, with shared header/footer across 21 pages.

---

## What's in this folder

```
uniang-expanded/
├── index.html                    Homepage (hero, overview, all sections)
│
├── about/
│   ├── index.html                Story overview — founded 1983, now 40+ years
│   ├── vision-mission.html       Detailed Vision & Mission
│   ├── values.html               All 5 values expanded
│   └── heritage.html             Thong Guan group story (1942 → today)
│
├── products/
│   ├── index.html                Products catalog & brand index
│   ├── food-beverage.html        Category 01 — with all F&B brands
│   ├── household-personal-care.html  Category 02 — with all HPC brands
│   ├── plastic-packaging.html    Category 03 — packaging range
│   │
│   ├── fn.html                   F&N (beverage)
│   ├── 888.html                  888 Tea & Coffee (heritage brand since 1942)
│   ├── alif-oil.html             Alif cooking oil
│   ├── djack.html                D'Jack snack food
│   ├── epaljac.html              EpalJac biscuits
│   ├── cleanmom.html             CleanMom detergents
│   ├── premier.html              Premier tissues
│   └── diapex.html               Diapex baby diapers
│
├── distribution.html             Network page + Sabah map + warehouse details
├── customers.html                Deep-dive on customer channels
├── careers.html                  Careers page
├── contact.html                  Contact form + all branch contacts
│
└── assets/
    ├── css/main.css              Shared stylesheet (49KB)
    └── js/main.js                Shared JS (scroll reveal, mobile menu, catalog tabs)
```

---

## Content accuracy

All content is drafted to combine:
- **Verified facts** from uniang.com, Thong Guan's site, JobStreet, MauKerja, The Star, The Edge, Crunchbase (company registration numbers, addresses, phone numbers, warehouse establishment years, parent company details, brand partner names)
- **Plausible professional copy** where information wasn't publicly available, written to match the established tone and the company's actual operating scale

**Real confirmed brand partners** (from JobStreet/MauKerja listings):
F&N, 888 (Thong Guan in-house), Alif Oil, D'Jack, EpalJac, CleanMom, Premier, Diapex.

**Real Thong Guan facts** (from thongguan.com/our-story and 2018 Star article):
- Founded 1942 by Ang Thong Guan in Sungai Lalang, Kedah, with RM50 and a bicycle
- Listed on KLSE in 1997 (now Bursa Malaysia, ticker TGUAN)
- Largest stretch film manufacturer in Malaysia
- ISO 9001, 14001, 45001 certifications
- First 33-layer nano-technology film line in Asia Pacific
- Bio-based PE partnership with Dow Chemical

---

## How to view locally

Just double-click `index.html` in a browser. It works as a static site — no server required.

To browse more naturally on macOS/Linux:
```bash
cd uniang-expanded
python3 -m http.server 8080
# then open http://localhost:8080
```

---

## How to deploy

Drop the whole `uniang-expanded/` folder onto any static host. Works with:
- **Netlify** — drag and drop the folder at https://app.netlify.com/drop
- **Vercel** — run `vercel` in the folder
- **GitHub Pages** — push folder contents to a repo, enable Pages
- **Cloudflare Pages** — connect repo or upload folder
- **Any cPanel / FTP hosting** — upload folder contents to `public_html/`

All free options give a live public URL for client review.

---

## How to convert to WordPress

Option A — **Simple pages**: Create a WordPress Page for each HTML file and paste the inner content (between `<section>` tags) into the block editor. Link to `main.css` via Additional CSS.

Option B — **Full theme**: Use the earlier WordPress theme I built (`jaya-uniang.zip`) as the base. For each new page here, create a corresponding WordPress Page Template in the theme folder.

---

## Links & navigation

Every page uses the same:
- Top bar (contact info, parent-company note)
- Sticky header with 6-item primary nav (Home / Story / Catalog / Network / Customers / Contact)
- Rich footer with 4 columns
- Bottom "next-page" navigation cards

Navigation is fully responsive and falls back to a hamburger menu on mobile.

---

## Design system

- **Colors**: burgundy `#6b1f2a` (primary) · saffron `#d99830` (accent) · blush `#f2d4cc` · ivory `#faf3e7` (background)
- **Fonts**: Instrument Serif (display, italic for emphasis) + Bricolage Grotesque (body)
- **All fonts loaded via Google Fonts** — no local font files needed

Edit the CSS variables at the top of `assets/css/main.css` to rebrand.

---

## Individual brand pages — template structure

Every brand page follows the same template:
- Breadcrumb
- Brand hero (image + facts table)
- Editorial narrative (intro + product ranges + outro)
- Next-brand navigation at bottom

Adding a new brand is a matter of copying one of the existing files and updating the content.

© 2026 Jaya Uni'ang Sdn. Bhd.
