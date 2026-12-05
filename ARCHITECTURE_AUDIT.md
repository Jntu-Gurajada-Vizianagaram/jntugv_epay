# JNTU-GV e-Pay architecture and security audit

**28 November 2026 · local working tree · release decision: keep live initiation paused.**

## Scope

Reviewed the Vite/React route tree, fee payloads, receipt/history flows, Express routes and controllers, SBI service, settlement configuration, MySQL models, package scripts, tracked file inventory and GitHub deployment workflow. Findings describe source behavior. Production infrastructure, bank-issued keys, historical transactions, installed server configuration and dependency advisories were not independently audited.

## Findings and disposition

| Priority | Evidence and impact | Disposition |
| --- | --- | --- |
| Critical | paymentController and paymentService previously accepted return/callback status before an independent bank check. The old success page could upgrade a pending response in the browser. A receipt could misstate whether funds arrived. | Active return, callback and receipt routes now rely on a matched bank inquiry and persisted status. Conditional updates protect settled records from delayed pending events. Finance must reconcile historical successes independently. |
| High | Public history and status endpoints returned model contents including payer and admission details. A generic decrypt endpoint and a known fallback secret widened exposure. | Removed the public decrypt and inquiry routes. Receipts require per-order HttpOnly cookie proof and return an explicit field allowlist. Legacy receipt pages and secureUrl utility remain as unused source for migration review. |
| High | backend/certs/key.pem and the integration verification log are tracked. Prior code appended decrypted and raw payment payloads. | Removed the active payload-file logger. Existing files and Git history still require restricted handling. Infrastructure owner must determine where the key was used, replace it there, review log access and arrange coordinated history remediation. Do not attach the raw log to tickets. |
| High | Initiation accepted merchant, return URL and split overrides from forms. Several fees still derive the payable amount from the browser. | Hosted form configuration and settlement instructions now come from the server. Strict INR input validation is in place. Finance-approved fee schedules, eligibility rules and server-side amount calculation are outstanding. |
| High | Root SSH deployment mutates a server checkout and builds on the production host. The private SDK tarball is present locally but ignored by Git. | Deployment now stops on command failure. Still needs a restricted release account, trusted SDK provisioning/checksum, reproducible CI builds, health checks and an independent rollback path. |
| High | Database initialization used automatic schema alteration. Payment and detail writes could partially succeed. | Disabled automatic alteration and made order/detail creation transactional. Still needs reviewed versioned migrations, backups with restore tests, and request idempotency to avoid a second order on retry. |
| Medium | Localhost peer checks can see a reverse proxy as loopback. Client and server schemas diverge, and some categories fall back to a generic split template. | Keep sandbox listeners isolated from public proxy routes. Require explicit per-category settlement approval before launch. Treat backend validation as authoritative. |
| Medium | Mock-bank source removal broke server imports. Docs described GET initiation and a production enable switch that did not reflect the routes. Test scripts named absent suites. | Fixed the active import, documented the active API and added isolated payment-integrity tests. The legacy integration-test command still needs a real UAT harness. |

## Current architecture and remaining work

1. **Order creation:** form → backend validator → beneficiary mapping → hosted SBI form → atomic order/detail persistence. Add a Finance-owned tariff catalogue and a unique client request identifier before live traffic.
2. **Reconciliation:** treat browser and push messages as notifications. The SDK inquiry must match the recorded order reference and amount. Confirm the actual inquiry field names, currency, merchant binding, authentication and retry rules with SBI in UAT. Add a durable reconciliation queue and a Finance exception view for pending or disputed orders.
3. **Receipt access:** browser-session references support recent payments. A matching cookie is required for every summary read. Set a persistent high-entropy RECEIPT_SIGNING_KEY across replicas. Add University identity or verified recovery before restoring cross-device history and detailed receipts. Do not expose old records solely by roll number.
4. **Operations:** introduce redacted structured events, inquiry rate limits, failure monitoring and restricted administrative access. Verify data retention with Finance and the privacy owner. Historical log and key remediation requires coordination outside this checkout.
5. **Release evidence:** mocked tests cover cookie scope, mismatched order/amount, conditional success and delayed notifications. Obtain bank sandbox fixtures and test MySQL rollback, duplicate submissions, concurrent callbacks, proxy routing, receipt ownership and deployment rollback before live activation.
