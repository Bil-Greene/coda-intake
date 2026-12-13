# Coda Intake

A single-page static intake form (`index.html`) used with the Coda Homes workflow.

## Hosting and how it goes live

Cloudflare Pages project `coda-intake`. Deploys automatically on push to `main` (Git Provider: Yes).

## Secrets and bindings

No Cloudflare KV, R2, or D1. No secrets. Never commit secret files.

## Working rules

- At the start of every session, pull the latest from GitHub before changing anything.
- Before building, propose a short plan in plain language and wait for Bil's OK.
- Do work on a branch, not main. Before anything goes live, give Bil the preview link and wait for his OK to merge.
- Explain things to Bil in plain language; he is not a developer.
- Canadian spelling. No em dashes in any public-facing copy.
