# Dependency security

Last reviewed: 2027-01-02

## Build boundary

Hexo processes source posts, theme templates, and configuration during
the build. GitHub Pages serves static files, not the Node.js parsers.
Keep deployment permissions in the Pages job on main only. Review new
inputs to the build, including contributions and imported feeds.

## Parser upgrades

The January 2027 lockfile resolves the seven December Dependabot alerts
and a further npm audit finding. The overrides in `package.json` upgrade
the consumers of the affected libraries, not the libraries in isolation:

- `hexo-util` uses `htmlparser2` 12 with `domutils` 4.2.0. This addresses
  excessive work in [subset removal](https://github.com/advisories/GHSA-42h4-gpjh-8xhf),
  [position comparisons](https://github.com/advisories/GHSA-pvqx-4ghw-x6gp),
  [search](https://github.com/advisories/GHSA-qx47-vpjg-465w), and
  [feed parsing](https://github.com/advisories/GHSA-67qx-9g9r-35qr), plus
  stack overflows in [lookups](https://github.com/advisories/GHSA-5pwf-qwq7-cwxj)
  and [text extraction](https://github.com/advisories/GHSA-f3vc-4w2g-4762).
- `hexo-renderer-marked` uses `jsdom` 31.3.0 with `parse5` 8.1.1 to fix
  [surrogate handling](https://github.com/advisories/GHSA-wp8c-jm64-5g84).
  Use Node.js 24.15+ on the 24.x line or Node.js 26+.
- The lockfile selects `js-yaml` 4.4.1 for the
  [resource consumption advisory](https://github.com/advisories/GHSA-2xrw-5p2q-h55j).

The earlier [deepmerge advisory](https://github.com/advisories/GHSA-gcqx-w48m-w2h4)
was withdrawn. It is not an accepted exception.

## Maintenance

Keep weekly Dependabot checks for npm and GitHub Actions. Revisit the
overrides on upstream releases and remove them when a clean install
resolves patched dependencies without them. Prefer upgrading and adapting
callers to downgrading or forcing audit fixes.

Run `npm ci`, `npm audit`, `npm run clean`, and `npm run build`. Check
generated article text, headings, links, tables of contents, Atom feed,
search index, and sitemap before deploying parser updates.
