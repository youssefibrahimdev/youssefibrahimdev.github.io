# Autobees Complete — landing page

Static landing page for the Autobees Complete Android app (لعبة «أتوبيس كومبليت»).

## Files

- `index.html` — the whole page (HTML + CSS in one file, RTL Arabic, mobile-first responsive)
- `assets/screens/home.png`, `room.png`, `history.png` — app screens used in the "شوف جواه إيه" section (mockups, sample data)
- `assets/fonts/cairo-regular.ttf`, `cairo-bold.ttf`, `cairo-black.ttf` — Cairo font (weights 400/700/900)
- `assets/favicon.svg` — cup mark
- `.nojekyll` — tells GitHub Pages to serve files as-is
- `Autobees-Complete-3.36.9.apk` — the Android build the download buttons serve (328 KB)

No build step, no dependencies. Open `index.html` in a browser, or serve the folder:

    python3 -m http.server 8000

## Download button

Both CTA buttons point at:

    Autobees-Complete-3.36.9.apk

The file sits in the repo root next to `index.html`, so the button is a relative link and the page has no
dependency on any other host. To ship a new build, replace that file (keep the same name or update the two
links in `index.html`), and update the version chip in the hero, the install step and the footer.

## Deploy to GitHub Pages

1. Create a public repo (e.g. `autobees-complete`) and push the contents of this folder to `main`:

       git init && git add . && git commit -m "landing page"
       git remote add origin https://github.com/<user>/autobees-complete.git
       git push -u origin main

2. Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
3. The page goes live at `https://<user>.github.io/autobees-complete/` within a minute or two.

## Layout checks

Rendered and inspected at:

- 390 × 7397 (phone) — single column
- 834 × 4837 (tablet) — 2-col steps/FAQ, 3-col cards and screens
- 1100 (desktop) — same as tablet with wider gutters
