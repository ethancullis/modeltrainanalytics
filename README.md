# ModelTrain Analytics

Static Cloudflare Pages launch site. Output directory: public. No build command or dependencies. See [brand and launch guide](BRAND-AND-ROADMAP.md).

## Local preview

    python -m http.server 8000 --directory public

`public/_headers` (including the Content-Security-Policy) is applied by Cloudflare Pages only, not by the local preview server. Check headers on the Pages preview URL.

## Not-found page

`public/404.html` must stay at the top level of `public/`. Without it, Cloudflare Pages treats the site as a single-page app and serves the homepage with HTTP 200 for every unknown URL.

## Shared files

`public/style.css`, `public/fonts/`, `public/_headers`, `public/logo.svg`, the PNG icons and `BRAND-AND-ROADMAP.md` are kept identical with the modeltrainsports repository. Change them in both.
