# TrailNest – SEO Test Site

A static demo website (hiking guides & outdoor blog) used for testing an SEO audit/fix platform.
Plain HTML + CSS, no build step. 17 pages, `robots.txt`, `sitemap.xml`, clean URLs via `vercel.json`.

## Run locally

```bash
npx serve .
```

## Deploy to Vercel

1. Push this repo to GitHub.
2. In Vercel: **Add New → Project → Import** this repo.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy.

If your production domain is not `https://seo-test-2-two.vercel.app`, find/replace that string in all `.html`, `sitemap.xml` and `robots.txt` files.
