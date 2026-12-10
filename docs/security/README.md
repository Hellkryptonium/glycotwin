# Security and privacy boundaries

This is an implementation summary, not a penetration test, compliance assessment or security certification. Do not infer HIPAA compliance, encryption-at-rest coverage or suitability for production clinical care from these controls.

## Implemented controls

- **Authentication:** signed short-lived JWT access tokens; opaque rotating refresh tokens stored as hashes; server-side active session checks; seven-day overall session limit. New passwords use scrypt, while existing bcrypt hashes are supported during compatibility. See [`auth.service.ts`](../../apps/api/src/modules/auth/auth.service.ts) and [`auth.middleware.ts`](../../apps/api/src/middleware/auth.middleware.ts).
- **Browser sessions:** the Next proxy uses an `HttpOnly`, `SameSite=Strict` refresh cookie, `Secure` in production; access token remains in memory. See [`auth.api.ts`](../../apps/doctor_dashboard/src/services/auth.api.ts) and API README.
- **Authorization/consent:** role and active-session guards; verified doctor checks; health record access requires an active relationship accepted by the patient. Revocation is retained in history. See [connection module](../backend/modules/README.md#module-map) and [database constraints](../database-schema.md#consent-workflow).
- **Input and transport boundaries:** Zod schemas, request-size limits, Helmet, exact-origin CORS, global and AI-specific rate limits, request IDs, and Pino redaction of authorization/cookies/referers/set-cookie. See [`app.ts`](../../apps/api/src/app.ts).
- **Secrets:** API credentials are server-side only; Gemini browser access uses a one-time ticket. Never commit `.env`, signing material or service credentials. `.gitignore` excludes environment files and private `docs/private/` notes.
- **Media:** optional private S3-compatible storage, owner checks, MIME/size constraints, upload verification and five-minute download URLs. Media is unavailable unless all B2 settings are configured.
- **Synthetic replay:** API requires development mode, demo mode, loopback database and an `@example.test` patient. Analytics excludes replay source values.

## AI and third-party processing

When enabled, patient message/image content and bounded server-selected profile/medication/glucose context are sent to Gemini. Clinician prompts and authorized patient summaries may also be sent. Review provider terms, retention, region, account settings and applicable consent before enabling for any real health information. No provider data-processing agreement, clinical governance, or user-facing data-retention guarantee is established by this repository.

Patient photo review provides rough food estimates or visible medication-label extraction; it does not verify medicine safety, validate prescriptions or give dosing instructions. AI responses must not be used for diagnosis or treatment. The NHANES/Pima model work is not connected to the care API.

## Known design limitations

- Database row-level security is not configured; authorization depends on correct API query/service guards.
- Audit metadata is application-controlled. Services must avoid credentials, tokens and unnecessary health data in it.
- Session refresh and account/deletion flows require operational review beyond unit tests.
- App/mobile logs, backups, storage retention, incident response, access monitoring, data subject processes and production key rotation require deployment-specific validation.
- Tester releases and website copy do not establish clinical readiness or certification.

Potential unresolved findings and private account/deployment/billing details belong only in the ignored `docs/private/` directory. Do not add them to tracked docs or issues without sanitization. No unresolved private finding is copied into this public-facing documentation set.