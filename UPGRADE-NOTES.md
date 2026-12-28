# VERALO v4.0 Upgrade Notes (2026-12-26)

This package is an upgraded v4.0 codebase. Government e-invoicing remains **out of scope** and is firmly disabled.

## Fixes and improvements applied in this upgrade

### Infrastructure & reproducibility
- Renamed `infra/failover-over` → `infra/failover-proxy` so the directory matches tests, README and documentation. Previously three tests failed to load because of the path mismatch.
- Generated `backend/package-lock.json` so `npm ci` is possible. Reproducible dependency installation is now supported (run `npm ci --ignore-scripts` in CI after committing the lockfile).
- Backend syntax lint: 92 JS files pass.
- Local HTML link check: 38 HTML files pass.
- Unit tests: 41 pass, 0 fail, 6 skipped (skips require a live PostgreSQL instance).

### AI / Fix All
- `runAI` now returns a clear structured error (`AI_PROVIDER_NOT_CONFIGURED`, HTTP 503) when no provider keys are configured, instead of a generic failure. Owner must supply at least one of: Groq, Google, Mistral, OpenRouter, OpenAI or Cloudflare keys.

### UI / UX
- Added CSS utilities for loading states (`.is-loading`), empty states (`.empty-state`), status colours (`.status-ok` / `.status-warn` / `.status-error`) and disabled button styling. These can be applied progressively across pages.

### Already solid (verified, not broken)
- Government e-invoicing is correctly gated (`GOV_EINVOICING_ENABLED` forced false) with honest UI copy on invoices and invoice-maker pages.
- Connectors correctly report `adapter_unavailable` / `not_implemented` and do not fake live sync.
- Client-upload, collaboration, suppliers, organisations, Fix All proposal/approval and assistant routes exist and have corresponding frontend.
- Quota `consume()` / `incrementUsage` exist and are used on storage ingest and several other paths.
- Email-in remains disabled with an explicit “not ready” response until domain + signature verification are configured by the owner.

## Items that still require owner / external action
These cannot be completed in code alone:

1. **AI provider keys** – required for assistant answers and Fix All proposals.
2. **Accounting connector credentials** (QuickBooks, Xero, Polish tools) + OAuth client IDs/secrets/redirect URIs and successful live token exchange + sync tests.
3. **Email-in** – inbound domain verification and signed webhook provider configuration.
4. **Stripe** – full plan price IDs, Tax, dunning, refund and proration verification in a real Stripe account.
5. **S3 / ClamAV / production database** – real credentials and operational restore tests.
6. **Legal / tax / penetration review**.
7. **Country-pack promotion** – evidence, gates and human reviewer process.

## Recommended owner next steps
1. Commit `backend/package-lock.json` and switch CI to `npm ci --ignore-scripts`.
2. Provision a staging PostgreSQL + MinIO/S3 and run the full migration + skipped DB tests.
3. Add one AI provider key and verify Fix All + assistant end-to-end.
4. Configure one accounting connector (start with CSV export which already works; then OAuth when credentials exist).
5. Run the failover drill against real primary/backup origins.
6. Complete legal and security review before production traffic.

## What was deliberately left alone
- Government e-invoicing (explicitly deferred to a future update).
- No deletion of existing functionality.
- No fake “working” buttons for features that need external credentials.
- Architecture preserved.
