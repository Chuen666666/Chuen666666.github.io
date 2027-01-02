# Hexo Blog

- `淳の神奇小網站` uses Hexo 8, Fluid, Node.js 24, and `Asia/Taipei`. Edit site options in `_config.yml` and Fluid options in `themes/fluid/_config.yml`. The live site is `https://chuen666666.com`.
- Write site content and public docs in Traditional Chinese. Keep agent and security docs in English. Preserve the author's voice and claims when editing. Prefer self-explanatory code. Add comments only to explain non-obvious constraints or decisions.
- Posts live in `source/_posts/`. Use matched YAML `---` delimiters, `YYYY-MM-DD HH:mm:ss` dates, lists for `categories` and `tags`, and booleans for `math`, `mermaid`, and `hide`. Omit an unused `excerpt` because Hexo expects a non-empty string when it is present. Preserve Hexo tags and `{% raw %}` blocks.
- Put images in `source/img/` and videos in `source/video/`. Use root-relative paths with exact filename casing. Edit sources rather than generated `public/`, `db.json`, `.deploy_git/`, or installed packages.
- Install with `npm ci`, build with `npm run clean` and `npm run build`, and preview with `npm run server`. Use `npm.cmd` if PowerShell blocks its script shim. For posts check front matter, excerpt, rendering and links. For theme or browser changes check affected pages at mobile and desktop widths.
- Use Node.js 24.15+ on the 24.x line (CI) or Node.js 26+. Review `SECURITY.md` before changing dependencies. Prefer patched current releases and adapt incompatible code. Update the lockfile and verify a clean build, rendered posts, tables of contents, Atom feed, search index, and sitemap.
- Publishing is explicit. A push to `main` deploys to GitHub Pages. The `publish` commit prefix can send Discord notifications. `npm run deploy` writes to a remote, and `npm run p` stages every change before pushing.
