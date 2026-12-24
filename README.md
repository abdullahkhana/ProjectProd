# Project Prod.

Self-hosted, standalone static website for **Project Prod.** — optimized for GitHub + Vercel deployment.

## Features
- 100% standalone static site (all pages, fonts, icons, CMS chunks, images, and videos self-hosted under `/assets`)
- All third-party badges, watermarks, analytics, and editor hooks removed
- Images converted to WebP with pre-generated responsive widths (`512`, `1024`, `2048`) served via `vercel.json` rewrites
- Fast-start MP4 video optimization, `font-display: swap` across all webfonts, and lazy-loaded below-the-fold images
- Immutable 1-year CDN caching for `/assets/*` and Edge SWR caching for HTML pages
- Clean URLs for every individual page (`/`, `/projects`, `/projects/*`, `/journal`, `/journal/*`, `/404`)

## Local Development
```bash
npm run dev
```

## Deploy to Vercel
Import this repository in Vercel with the default **Other / Static** preset (no build command needed; output directory `.`). `vercel.json` handles clean URLs, responsive image rewrites, and CDN cache headers automatically.
