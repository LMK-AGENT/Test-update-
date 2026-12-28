# Project Zero X v4.0 completion patch report

## Implemented in this patch

- Added migration `013_v4_organisations_collaboration.sql` and registered it in the runtime migrator and migration idempotency checker.
- Added organisations, organisation members, workspace members, role assignment, seat checks, customer reviewer assignments, notifications, comments, saved views, email-in settings storage and a central audit log.
- Added workspace, seat and connector enforcement plus configured overage-cap checks. Usage consumption now reads the current plan from the database, so Stripe plan changes are reflected without waiting for a stale JWT claim.
- Strengthened Stripe subscription reconciliation for `customer.subscription.updated` and `customer.subscription.deleted`, including price-to-plan lookup, stale-event ordering, portal cancellation-at-period-end state and billing usage reporting.
- Added evidence-linked AI Fix All proposals, Group B proposal handling, explicit Group C manual-review outcomes, approval/rejection, separate corrected document copies and ZIP export of approved corrected data.
- Added assistant explain, summarise, search and report endpoints, plus a proposal-decision endpoint.
- Added OCR metadata for heuristic language hints, page-level multi-invoice grouping and document-type classification.
- Connected the invoice page's existing S3 multipart resumable upload API to a visible bulk uploader; added supplier and collaboration pages, customer reviewer UI, notifications, comments, saved views, version history, email-in settings and `cookies.html`.
- Added targeted tests for the new migration registration, ZIP generation and OCR helper behavior.

## Verification completed (original patch)

- Backend syntax lint: passed, 83 JavaScript files checked.
- Local HTML link check: passed, 38 HTML files checked.
- Focused tests: passed, 13 tests (`core.test.js` and `organisations-fixall.test.js`).
- ZIP archive integrity: checked with `unzip -t`, passed.

## 2026-12-26 upgrade verification

- Failover Worker directory renamed to `infra/failover-proxy` (was `failover-over`). Tests that previously failed to load now pass.
- `backend/package-lock.json` generated. Reproducible `npm ci` is now possible.
- Backend syntax lint: 92 JavaScript files checked — passed.
- Local HTML link check: 38 HTML files — passed.
- Full unit suite in this environment: 41 passed, 0 failed, 6 skipped (DB-dependent tests).
- AI service returns explicit `AI_PROVIDER_NOT_CONFIGURED` (503) when no keys are present.
- CSS loading / empty / status utilities added.
- Government e-invoicing remains forced off with honest UI messaging.
- See `UPGRADE-NOTES.md` for the full upgrade summary.

## Still requires external/deployment verification (owner action)

1. **Commit the lockfile** and switch CI to `npm ci --ignore-scripts`.
2. **Full test suite / database migration:** run against a real PostgreSQL instance; execute all migrations and the previously skipped isolation / queue / rate-limit tests.
3. **Accounting integrations:** QuickBooks, Xero and the four Polish tools remain explicitly unavailable until real provider credentials, OAuth exchange/refresh, tenant mapping and successful live sync tests are supplied.
4. **Email-in:** remains disabled until signed inbound webhook verification and a verified receiving domain are configured.
5. **AI:** proposal and assistant generation requires at least one configured AI provider key. Without one, Fix All safely produces no proposed field changes and the API returns a clear configuration error.
6. **OCR quality:** language detection is currently a text-based heuristic; multi-invoice detection groups pages using invoice-header markers and will not reliably split two invoices printed on the same page. Validate on real multilingual documents.
7. **Corrected-copy format:** the ZIP contains approved corrected JSON data copies and identifiers, not newly rendered replacement PDFs. Every corrected copy remains in `needs_review` until the normal human validation process approves it.
