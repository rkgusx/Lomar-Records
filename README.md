# Loma Records — Retro / Modern Identity

This version is based on the **earlier modern website**, not the fully retro redesign. It keeps the oversized typography, strong grids and interactive motion while introducing a restrained vintage soul palette and the supplied PNG logo.

## Open
Open `html/index.html` in your browser or use VS Code Live Server.

## Folder guide
- `html/` — index, about, shows, shop (one HTML per page)
- `css/base.css` — shared typography, colors, header, footer, brand logo
- `css/index.css`, `about.css`, `shows.css`, `shop.css` — page-specific styles
- `js/main.js` — menu, reveal and interactions
- `images/loma-logo.png` — your supplied logo (replace here if needed)
- `media/` — your original motion videos

## Replace images
Place your photographs in `images/` and use `../images/filename.jpg` in the HTML files.

## Notes
Shows and merch entries are conceptual placeholders, not real booking or checkout. Social links point to the platform home pages until replaced.


## Media update / replace your exports
- Instagram: replace media/instagram-post.mp4 (already updated).
- Posters: replace media/poster-01.gif, poster-02.gif, poster-03.gif with your animated originals. No HTML changes needed.
- Logo: replace media/logo-ident.gif with your animated original. In html/index.html and html/about.html, search LOGO GIF, remove `hidden` from the img tag and add `hidden` to the video tag. The old MP4 is visible by default because the uploaded logo is a black still.
- Uploaded GIFs were actually single-frame PNGs; poster placeholders were converted to valid static GIF files.
- All event listings are fictional.
