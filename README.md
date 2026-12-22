# Wes Tolbert Recommendations — Catalog Data

This repository holds the live catalog for [wes-tolbert-books.lovable.app](https://wes-tolbert-books.lovable.app) in a single file: **catalog.json**.

The site loads its books, categories, products, and mental models from this file at runtime. Editing the file updates the store — no site rebuild needed.

## catalog.json structure

- `categories` — the store's category tabs (Books, Electronics, Home Goods, Health Products, Services, Finance, Travel)
- `books` — book listings: title, author, genre, themes, cover, description, `amazonUrl` / `audibleUrl` (stored clean; the site adds the Associates tag at render), price, rating, year, curated `list`, and linked `mentalModels`
- `products` — non-book listings. Amazon products use `amazonUrl`; referral/service listings use `externalUrl` + `ctaLabel` with `referral: true`, and may appear in extra categories via `alsoIn`
- `mentalModels` — the Mental Model Warehouse entries books can reference by id
- `listOptions` — the curated shelf labels (Staff picks, New arrivals, Trending now)

Amazon and Audible URLs are always stored without the `?tag=` parameter; the site appends the Associates tag when rendering.

## catalog-slim.json (generated — do not hand-edit)

Since 2026-12-22 the site's client refresh downloads **catalog-slim.json**,
identical to catalog.json except `products[].image` data URIs are replaced
with `/media/catalog-product/<id>` URLs served by the site from this repo's
catalog.json. catalog.json remains the single source of truth.

After ANY catalog.json edit: run
`node ~/workspace/site-repo/scripts/generate-catalog-slim.mjs`
and push **both** files. If slim lags, the site shows slightly stale
listings — never broken.
