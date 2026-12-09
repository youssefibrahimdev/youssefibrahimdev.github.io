# Autobees Complete - landing page

Static landing page for the Autobees Complete Android app (لعبة «أتوبيس كومبليت»), served by GitHub Pages at
https://youssefibrahimdev.github.io/

## Files

- `index.html` - the whole page (HTML, CSS and a small progressive-enhancement script in one file; RTL Arabic)
- `home.png`, `room.png`, `history.png` - app screens used in the "شوف جواه إيه" section (mockups, sample data)
- `cairo-regular.ttf`, `cairo-bold.ttf`, `cairo-black.ttf` + `OFL.txt` - Cairo font (SIL OFL 1.1)
- `favicon.svg` - cup mark
- `.nojekyll` - tells GitHub Pages to serve files as-is

No build step and no dependencies. Open `index.html` in a browser, or serve the folder with
`python3 -m http.server 8000`.

## Download button and download counts

Both download buttons point at the GitHub Release asset:

    https://github.com/youssefibrahimdev/youssefibrahimdev.github.io/releases/download/v3.36.9/Autobees-Complete-3.36.9.apk

GitHub counts every download of that asset itself, so the number is the real number of file downloads, with no
third-party analytics and no server of our own. The count is visible on the release page:

    https://github.com/youssefibrahimdev/youssefibrahimdev.github.io/releases

To ship a new build: create a new release (tag like `v3.36.10`) with the new APK attached, then update the two
button links in `index.html` and the version chip in the hero, the install step and the footer.

## Interactions

- Scroll reveals: `IntersectionObserver` adds `.rv-in` as sections enter the viewport. Without JavaScript (or with
  `prefers-reduced-motion: reduce`) nothing is hidden - the content is always readable.
- FAQ accordion: buttons with `aria-expanded`; panels stay open in the HTML, so with JavaScript off every answer
  is readable. With JavaScript on, one panel opens at a time.
