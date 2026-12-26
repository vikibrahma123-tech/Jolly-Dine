# Jolly Dine Restaurant — Website

Aesthetic one-page website for **Jolly Dine Restaurant**, Bongaigaon
("Where food meets love — the best aesthetic restaurant in Bongaigaon").
Style inspired by [loroeats.com](https://www.loroeats.com/).

Pure HTML/CSS/JS in a single `index.html` — no build step, no dependencies.

## Run locally

Open `index.html` in any browser, or serve the folder statically:

```bash
npx serve .
# or
python -m http.server 8000
```

## Deploy on Vercel

1. Push this repo to GitHub (already done for `vikibrahma123-tech/Jolly-Dine`).
2. Go to [vercel.com](https://vercel.com) → **Add New → Project** → import `Jolly-Dine`.
3. Framework preset: **Other**. Build command & output directory: leave defaults
   (the site needs no build — `vercel.json` handles clean URLs + image caching).
4. Click **Deploy**. Every future `git push` to `main` auto-deploys.

Alternatively with the Vercel CLI:

```bash
npm i -g vercel
vercel --prod
```

## Project structure

```
index.html          # the entire site (markup, CSS, JS)
images/
  logo.png          # JD monogram (header, footer, favicon)
  hero.jpg          # dining-room hero photo
  specials.jpg      # thali plate (story section)
  banquet.jpg       # banquet table (events + visit)
  dining.jpg        # guests under pendant lights
  hall.jpg          # entrance hall (visit card)
  lights.jpg        # pendant-lights ambience
  biryani.jpg       # biryani & curry bowls
  curry.jpg         # chicken curry close-up
  spread.jpg        # family-style table spread
  entrance.jpg      # gold-sign entrance (visit card)
  raw/              # original Google Maps downloads (archive)
vercel.json         # clean URLs + image cache headers
```

Photos are the restaurant's real Google Maps photos; `images/raw/` keeps the
original downloads. All paths in `index.html` are relative, so the site works
from any host/subpath.

## Editing

- **Menu & prices** — the `MENU` object near the bottom of `index.html` (script section).
- **Testimonials / Instagram highlights & grid** — `TESTIMONIALS`, `HIGHLIGHTS`, `INSTA` arrays in the same script.
- **Order links** — search `zomato.com` / `swiggy.com` in `index.html` (booking drawer + footer).
- **Phone/bookings** — `+91 8638393064` appears in drawer, events, visit, and footer.
- **Logo** — replace `images/logo.png` (keep the same filename to avoid caching issues).
- **Address/hours** — Visit section + footer ("Say Hello" column).
