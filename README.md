# ModelTrain Analytics

The landing page for the tracker at app.modeltrainanalytics.com. The tracker itself is a separate Worker in the private modeltrain repository; this site only explains it and links to its `/signup`, `/login`, `/terms`, `/privacy` and front page (the public record).

Static Cloudflare Pages site. Output directory: public. No build command or dependencies. See [brand and launch guide](BRAND-AND-ROADMAP.md).

## Local preview

    python -m http.server 8000 --directory public

`public/_headers` (including the Content-Security-Policy) is applied by Cloudflare Pages only, not by the local preview server. Check headers on the Pages preview URL.

## Content rules

- The play on the page is made up and labeled as an example. Never put real bettor or wallet names here.
- No record numbers are written into the page, because they would go stale. It links to the live record instead.
- `public/landing.css` holds the styles only this site uses.
- The tracker loads its fonts from `public/fonts/`. Don't move or rename them.

## Not-found page

`public/404.html` must stay at the top level of `public/`. Without it, Cloudflare Pages treats the site as a single-page app and serves the homepage with HTTP 200 for every unknown URL.

## Shared files

`public/style.css`, `public/fonts/`, `public/_headers`, `public/logo.svg`, the PNG icons and `BRAND-AND-ROADMAP.md` are kept identical with the modeltrainsports repository. Change them in both.

`BRAND-AND-ROADMAP.md` still describes this site's earlier research role; this README is the current description.
