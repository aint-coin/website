# aintcoin.org

Aintcoin website — https://aintcoin.org

Plain static site, no build step: `index.html`, `style.css`, `favicon.png`,
`sitemap.xml` and `CNAME`.

## Deployment

The live site is published from **this** repository (`aint-coin/website`).

* **GitHub Pages** — branch `main`, folder `/`, custom domain `aintcoin.org`
  (see `CNAME`). Pushing to `main` republishes the site.
* **Cloudflare** — zone `aintcoin.org` proxies `aintcoin.org` and
  `www.aintcoin.org` (CNAME) to `aint-coin.github.io`.
* `anoncms/aintcoin.org` is the upstream fork parent and no longer owns the
  custom domain; it only keeps the legacy mirror at
  https://anoncms.github.io/aintcoin.org/.
