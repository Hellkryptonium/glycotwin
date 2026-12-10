# Project status

Status is based on the checked-in source, tests, current public site and release artifacts reviewed on 2026-12-10. "Implemented" means a source path exists; it does not imply a clinical validation or complete live integration test.

| Capability | Status | Evidence / boundary |
| --- | --- | --- |
| Doctor/patient authentication and account management | Implemented; API tests present | Auth module and [`auth.test.ts`](../../apps/api/tests/auth.test.ts); doctor verification remains a separate server policy |
| Consent-based doctor-patient relationship | Implemented; API route tests present | Invitation, patient accept/decline and revoke; active relationship gates doctor reads |
| Manual glucose records and descriptive analytics | Implemented; API tests present | CRUD, history and range analytics; not diagnostic interpretation |
| Lifestyle, medication/dose, timeline and care workflows | Implemented in API and clients | Patient-owned records; doctor read access scoped to active relationship |
| Health Connect glucose import | Implemented in source; device verification required | User permission, seven-day read, source provenance and idempotent API import |
| Wear OS glucose/activity communication | Implemented in source; hardware/end-to-end verification limited | Opt-in Data Layer sync; phone mediates authenticated upload; optional sensors |
| Gemini assistance | Implemented conditionally; provider operation not verified here | Patient chat/image review, doctor chat/conversations and Gemini Live; off by default, requires provider key |
| Media storage | Implemented conditionally | Backblaze B2 integration and signed URLs; requires full B2 configuration |
| Android CI/CD | Implemented and live beta releases verified | Manual phone beta 3 and watch beta 1 workflows/releases; tester builds using synthetic data |
| Pima ML API | Implemented, artifacts not present in checkout | Requires locally downloaded Pima CSV and generated model artifact; independent of care path |
| NHANES research | Implemented experiment and reports; no production integration | Offline cross-sectional analysis; its final report promotes no user-facing classifier |
| ML public host | Unverified | Fetch did not provide verifiable page/service output; not represented as operational |

## Explicitly not established

- No clinical validation, diagnostic accuracy, clinical effectiveness, calibrated personal risk, or future-onset prediction.
- No direct, continuous CGM integration; Health Connect imports available glucose records with user permission.
- No demonstrated integration to an EHR, claims system or clinical laboratory.
- No evidence here of HIPAA certification/compliance, production security assessment or formal clinical governance.
- No app load/latency/throughput benchmark suite.

## Public links checked

- Website: [`glycotwin.me`](https://glycotwin.me) and [`glycotwin.vercel.app`](https://glycotwin.vercel.app).
- API: [`/health`](https://api.glycotwin.me/health) returned `status: ok`; root `/` returns 404.
- Phone tester APK: [phone beta 3](https://github.com/Hellkryptonium/glycotwin/releases/tag/android-phone-beta-3).
- Wear OS tester APK: [watch beta 1](https://github.com/Hellkryptonium/glycotwin/releases/tag/android-watch-beta-1).
- Demo video: none found in repository or public-site links; not published in the landing page.
- ML host: not verifiable by page extraction during this review; omitted as an operational link.

See [architecture](../architecture/README.md), [testing](../testing/README.md), [research](../ml/README.md), and [prioritized follow-up](../project/README.md#prioritized-improvements).

## Prioritized improvements

1. Define and execute a privacy/security review for health data, Gemini provider handling, backup/retention, incident response, and operational access controls before using non-synthetic data.
2. Verify paired phone/watch and Health Connect flows on supported devices, including denial/revocation, offline retry, duplicate delivery and account switching.
3. Add independently validated API/dashboard integration coverage and clarify/automate PostgreSQL migration promotion/rollback procedures.
4. If research continues, pre-register NHANES target/eligibility and evaluate with survey design and an independent external cohort before considering any product use. Keep the existing no-classifier disposition until evidence changes.
5. Add reviewed screenshots from synthetic demo accounts and publish a demo video only when one exists.