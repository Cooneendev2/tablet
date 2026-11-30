# Tablet return pages

Static pages for the NFC stickers on company tablets. Scanning a sticker opens a page that says where that tablet belongs.

Plain HTML and CSS only: no JavaScript, cookies, forms, logins or tracking.

## Files

```
public/              <- everything Cloudflare publishes
  sewing.html        -> https://YOUR-DOMAIN/sewing
  cutting.html       -> https://YOUR-DOMAIN/cutting
  warehouse.html     -> https://YOUR-DOMAIN/warehouse
  404.html           -> shown for any address that doesn't exist
  styles.css         -> shared design for every page
README.md            <- this file (not published)
```

## Deploy to Cloudflare Pages

1. Push this repository to GitHub.
2. In Cloudflare, go to **Workers & Pages > Create > Pages > Connect to Git** and choose the repository.
3. Use these build settings:
   - Framework preset: **None**
   - Build command: leave blank (or `exit 0`)
   - Build output directory: `public`
4. Save and deploy. Every push to the main branch redeploys automatically.

Cloudflare Pages serves `sewing.html` at `/sewing` automatically, so nothing else needs configuring. Leave Cloudflare Web Analytics switched off for this project.

## Write the NFC stickers

1. Install a free app such as NFC Tools (iPhone or Android).
2. Choose **Write > Add a record > URL** and enter the full address, e.g. `https://YOUR-DOMAIN/sewing`.
3. Hold the phone to the sticker to write it.
4. Test each sticker with both an iPhone and an Android phone.
5. Only lock a sticker once the address is final. Locking cannot be undone.

## Add a location

1. Copy a page, e.g. `public/sewing.html` to `public/packing.html`.
2. Change the word "Sewing" in the two places it appears: the `<title>` line and the `<span class="location">` line.
3. Commit and push. The page goes live at `/packing`.

Type the name normally ("Packing"); the stylesheet shows it in capitals. Names up to 10 letters stay on one line even on the smallest phones. Two-word names such as "Quality Control" wrap neatly onto two lines.

## Change the colours

Edit the values at the top of `public/styles.css`. Every page updates together.

## Preview on your computer

Open any location page in `public/` in a browser. (The 404 page only shows its styling once it is on Cloudflare.)

## If Cloudflare only offers a Workers project

Pages is the simplest option. If your account only offers a Workers project, add this file as `wrangler.jsonc` in the repository root. It serves the same static files, and no Worker code runs.

```jsonc
{
  "name": "tablet-return",
  "compatibility_date": "2026-11-30",
  "assets": {
    "directory": "./public",
    "not_found_handling": "404-page"
  }
}
```
