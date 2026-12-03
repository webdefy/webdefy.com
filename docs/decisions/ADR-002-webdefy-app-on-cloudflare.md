# ADR-002: The Webdefy app runs on Cloudflare

- Date: 2026-12-03
- Status: accepted (decided by Russel, 2026-12-03)
- Supersedes: ADR-001 once the app goes live on webdefy.com
- Resolves: issue #4

## Context

webdefy.com is moving from a static agency site to the Webdefy app: a curated timeline with a database, sign-in, a feed made on the fly by agents, and an overnight curation pipeline. The spec ("Webdefy app: product and architecture v1", decision D8) assumed Cloudflare. Issue #4 asked whether to stay on Vercel (Pro, since Hobby is non-commercial and the studio pages sell services) or move.

The database is a managed Postgres with pgvector (Neon) either way, so the choice is where the app, the cache and the agent jobs run.

## Decision

The Webdefy app runs on Cloudflare:

- Workers for the site and API (Astro with the Cloudflare adapter).
- Hyperdrive in front of Neon Postgres (pgvector), for pooled connections and query caching from every region.
- Workers KV for the on-the-fly feed cache (spec D18).
- Workflows and Queues for the agents; Cron Triggers for overnight jobs.
- Containers, or GitHub Actions at first, for the Python curation pipeline.
- Cloudflare Access in front of admin.webdefy.com.
- DNS stays on Cloudflare, as today.

## Why

- Agents are core. Workflows, Queues, Cron and Containers sit on one plan, which suits the curation pipeline and the onboarding agents better than request-shaped functions.
- The feed cache is native (KV), with no extra vendor.
- Cost for a solo builder: the Workers Paid plan has a $5 monthly minimum per account with no egress charges, against $20 per developer seat on Vercel Pro.
- DNS, bot checks (Turnstile) and the 301 redirects in the spec are already on Cloudflare.

What we give up: Vercel's developer experience and previews are better. Cloudflare's preview URLs and rollbacks cover most of it. Astro with Hono keeps the app portable if this needs revisiting.

## Consequences

- The static site stays on Vercel until the app replaces it. At cut-over, the redirects and security headers in `vercel.json` must be ported to the Worker, and the DNS records changed. DNS changes need Russel's approval first.
- The app lives in its own repo; this repo keeps the static site until cut-over.
- Secrets (Cloudflare API token, Neon connection string, email and AI keys) are set by Russel in Cloudflare and GitHub, never committed.
