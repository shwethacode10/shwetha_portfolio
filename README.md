# Shwetha S — Portfolio

Personal portfolio of Shwetha S, UX/UI and Forward Deploy Designer.

**Live site:** https://shwethas.com/

A single-page static site (`index.html` + `assets/`), no build step. Works on phones, tablets and desktops.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy

Hosted on Cloudflare Pages, connected to this repo. Any push to `main` redeploys https://shwethas.com.

## SEO

- Title, meta description, canonical URL
- Open Graph and Twitter card tags with a 1200×630 share image (`assets/og-image.jpg`)
- JSON-LD structured data (`Person`, `WebSite`)
- `robots.txt` and `sitemap.xml`
- Lazy-loaded, compressed images

## UAT (testing) site

- **UAT:** https://uat.shwethas.com — built from the `uat` branch. Not indexed by search engines.
- **Production:** https://shwethas.com — built from `main`.

Workflow: push changes to `uat`, check them on the UAT site, then merge `uat` into `main` to go live.
