# webdefy-site (webdefy.com)

Static site, deployed by Vercel from `main`; every pull request gets a Vercel preview URL.

- No build step: plain HTML, CSS and JS. `vercel.json` holds redirects and security headers. Change it with care.
- Bump the version query on CSS/JS links when styles change, so returning visitors get the update.
- Keep `sitemap.xml`, `robots.txt` and `llms.txt` in step with pages you add or remove.
- Check before a PR: open the changed pages locally (`python3 -m http.server`), then make sure CI is green (secret scan + internal links).
