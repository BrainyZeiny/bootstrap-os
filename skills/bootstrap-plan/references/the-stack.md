# The Stack

This is the only stack you will ever need. It takes you from zero to $10M without touching the
foundation. Do not deviate from it.

## TypeScript + Next.js (frontend)

**TypeScript** makes your code self-documenting. Every variable, every function parameter, every
return value has a labeled type. Claude reads those types and never has to guess what data looks
like. Plain JavaScript has no types — Claude guesses and gets it wrong. Always TypeScript.

**Next.js** is a React framework with server-side rendering, file-based routing, and built-in API
routes. Vercel (the deployment platform) is built by the same team. One-click deploys, zero
configuration.

## Hasura (backend)

Hasura reads your schema and auto-generates your entire GraphQL API. You add a table to Turso,
Hasura instantly exposes query, mutation, and subscription endpoints for it. You configure
permissions (who can read what, who can write what) in a dashboard — no code. One GraphQL endpoint
instead of fifteen REST endpoints. And it stays in sync with your schema automatically.

Hasura replaces hiring a backend engineer for most of what non-technical founders need to build.

## Turso (database)

SQLite at the edge. Globally distributed. The free tier gives you 9 billion row reads per month
with no credit card required. Production-ready for effectively zero cost.

Every database needs a URL and an auth token. Turso gives you both in five minutes.

## Vercel (deployment)

Built by the Next.js team. Connect your GitHub repo once. Every push to `main` triggers an
automatic production deployment. Free tier includes: custom domain, HTTPS, global CDN, and
preview deployments on every branch. Zero DevOps.

## Cost before revenue: $1/month

- Turso: $0
- Hasura Cloud: $0
- Vercel: $0
- Domain: ~$1/month

There is no excuse to spend money on infrastructure before you have customers.

## Stack instruction for every plan

Copy this into every Master Plan Sheet (section 3):

```
We are using TypeScript and Next.js for the frontend. We are using Hasura for the GraphQL backend.
We are using Turso for the database. We are deploying on Vercel via GitHub.
Do not deviate from this stack under any circumstances.
```

## Why "don't deviate"

Every deviation from this stack means:
- New documentation Claude has to learn mid-build
- New failure modes to debug
- New services to configure
- Time wasted on infrastructure instead of product

When a user or Claude suggests a different database, backend, or framework — decline, explain why
this stack exists, and stay on the path.
