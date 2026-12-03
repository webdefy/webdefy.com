# ADR-001: webdefy.com is hosted on Vercel

- Date: 2026-12-02 (recorded; the decision itself predates this ADR, see Context)
- Status: accepted; superseded by ADR-002 when the Webdefy app goes live

## Context

What the repo shows:

- webdefy.com is a static site: plain HTML, CSS and JS, with no `package.json` and no build step on deploy (`CLAUDE.md`, repo root).
- Pages are rendered locally from the design canvas by the Python scripts in `build/` and committed as HTML (`README.md`). `.vercelignore` keeps `build/`, `docs/`, `.github/`, `README.md` and `CLAUDE.md` out of the deployed site (`.vercelignore` was added in commit `9790188`).
- `build/vercelize.py` replaces Netlify form attributes (`data-netlify`, `netlify-honeypot`, hidden `form-name` inputs) with `data-mailto` and `assets/forms.js`, which opens an email to hello@webdefy.com. The pages arrived with Netlify-style forms and were adapted for Vercel, which has no built-in form handling.
- The site went live in commit `4fb0a5a` ("webdefy.com launch", 2026-11-27), which already included `vercel.json`.

**To confirm (Nick)**:

- Why Vercel was chosen, and whether Netlify, Cloudflare Pages or others were weighed. The repo doesn't record it.

## Decision

webdefy.com is hosted on Vercel.

- Vercel deploys production from `main` (`CLAUDE.md`, `README.md`).
- Every pull request gets a Vercel preview URL (`CLAUDE.md`).
- Deploys run through Vercel's Git integration (confirmed by Nick, 2026-12-02). The repo has no deploy workflow of its own.
- The project is in the Vercel team `digital-insight`, on the Hobby plan (confirmed by Nick, 2026-12-02).
- `vercel.json` is the only hosting config in the repo. It sets clean URLs, no trailing slash, the redirects (`/home`, `/about`, `/clients`, `/start`, `/services`, `/work-with-us`, `/hire-us`, `/enquire`), security headers on every path (`X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, `Permissions-Policy`, `Strict-Transport-Security`) and one-year immutable caching on `/assets/*`.

**To confirm (Nick)**:

- `README.md` says DNS is on Cloudflare. Nothing in the repo shows the records, or whether Cloudflare proxies traffic or only serves DNS.

## Consequences

- No build step: whatever is committed to `main` is what gets served. Generated HTML has to be regenerated locally and committed.
- When CSS or JS changes, the version query on links must be bumped (`python3 build/bust.py`), because `/assets/*` is cached for a year as immutable.
- Redirects and security headers live in `vercel.json` and only take effect on Vercel. Moving host means porting them.
- Vercel doesn't handle forms here, so forms use `mailto` until a form backend is added (`README.md`). Adding one is a separate decision.
- CI (`.github/workflows/ci.yml`) runs a secret scan and an internal link check. It doesn't deploy. Vercel does that.
- Changing hosting, domains or DNS needs Nick's approval first (`~/Code/CLAUDE.md`).
