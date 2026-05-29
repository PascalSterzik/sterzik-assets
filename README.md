# sterzik-assets

CDN for Sterzik Solutions client brand assets (fonts, images, etc.), served from Vercel with permissive CORS so assets can load from any origin (Klaviyo, client sites, landing pages, email tools).

**Live base URL:** https://sterzik-assets.vercel.app

## How it works

- Everything under [`public/`](public/) is served at the site root. Vercel uses `public/` as the output directory, so `public/sportgrips/fonts/x.woff2` is reachable at `/sportgrips/fonts/x.woff2` (no `/public/` in the URL).
- [`vercel.json`](vercel.json) sets `Access-Control-Allow-Origin: *`, allowed methods `GET, HEAD, OPTIONS`, and a 1-year immutable cache on every asset.
- Pushes to `main` auto-deploy to production via the Vercel + GitHub integration.

## Folder convention

One folder per client under `public/`, then per asset type:

```
public/
  <client-slug>/
    fonts/
    images/
    ...
```

Current clients:

- `sportgrips/` ITC Avant Garde Gothic Pro (Book 400, Bold 700) plus `sportgrips.css`

## Adding new assets

1. Drop files under `public/<client-slug>/<type>/` (create the client/type folder if it is new).
2. Commit and push to `main`:
   ```bash
   git add public/
   git commit -m "Add <client> <asset>"
   git push
   ```
3. Vercel auto-deploys. The asset is then live at `https://sterzik-assets.vercel.app/<client-slug>/<type>/<file>`.

## Using the SportGrips fonts

Reference the stylesheet, then use the family. CORS is open, so this works from Klaviyo and any other origin:

```html
<link rel="stylesheet" href="https://sterzik-assets.vercel.app/sportgrips/fonts/sportgrips.css">
<style>
  body { font-family: "ITC Avant Garde Gothic Pro", sans-serif; }
</style>
```

Available weights: `400` (Book) and `700` (Bold).
