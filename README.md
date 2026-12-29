# LM IT — lmitsupport.com

Static website for LM IT, served by the existing Cloudflare Worker `lmitsupport` using Workers Static Assets.

## Layout

- `public/` — files that are published (`index.html`, `pricing.html`, `styles.css`, `favicon.svg`, `sitemap.xml`, `robots.txt`)
- `wrangler.jsonc` — Worker name and asset directory (not served publicly)

## Local preview

```sh
npm install
npm run dev
```

## Deploy

Cloudflare Workers Builds is connected to this repository. Pushes to `main` run `npx wrangler deploy`. The Worker name in `wrangler.jsonc` must stay `lmitsupport` so Git deploys target the existing Worker and custom domains.
