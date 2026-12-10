# Infrastructure and releases

## Verified topology

- The public website resolves at [`glycotwin.me`](https://glycotwin.me) and [`glycotwin.vercel.app`](https://glycotwin.vercel.app). The dashboard README describes a Vercel deployment rooted at `apps/doctor_dashboard`.
- The API responds successfully at [`https://api.glycotwin.me/health`](https://api.glycotwin.me/health). The service root `/` returns 404; use `/health` or `/api/v1/health`.
- The public download page resolves and currently links phone beta 3 and watch beta 1. Release files are attached to GitHub Releases. Current beta releases are tester builds and explicitly say to use synthetic data.
- `ml.glycotwin.me` did not return verifiable content to the documentation fetcher; this documentation does not claim that public ML service is operational.

No credentials, account emails, billing information or private deployment identifiers are documented here. Keep such details under the ignored `docs/private/` path.

## Environment variables

### API

`apps/api/src/config/env.ts` is authoritative; sanitized names/defaults are in [`apps/api/.env.example`](../../apps/api/.env.example).

| Variable | Required / behavior |
| --- | --- |
| `NODE_ENV` | `development`, `test`, `production`; default development |
| `DEMO_MODE` | Boolean string; production rejects true |
| `AUTO_APPROVE_DOCTOR_SIGNUPS` | Boolean; default false; changes new signup activation only |
| `AI_ENABLED` | Boolean; default false; true requires Gemini key |
| `GEMINI_API_KEY` | Required only when AI is enabled; never expose to clients |
| `GEMINI_MODEL`, `GEMINI_LIVE_MODEL` | Model identifiers; code defaults are in `env.ts` |
| `PORT`, `HOST` | Listener; defaults `5050`, `0.0.0.0` |
| `DATABASE_URL` | Required PostgreSQL URL |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | Required secrets, at least 32 characters each |
| `JWT_ISSUER`, `JWT_AUDIENCE`, `BCRYPT_ROUNDS` | Token validation/legacy password settings; defaults in `env.ts` |
| `FRONTEND_ORIGIN` | Required exact browser origin for CORS and production WebSocket origin checks |
| `B2_BUCKET`, `B2_ENDPOINT`, `B2_KEY_ID`, `B2_APPLICATION_KEY` | Optional, but all four must be configured together for private media |

### Doctor dashboard

[`apps/doctor_dashboard/.env.example`](../../apps/doctor_dashboard/.env.example) lists `API_PROXY_TARGET` (preferred API base URL) and `NEXT_PUBLIC_LIVE_WS_URL` (explicit Live WebSocket origin). `NEXT_PUBLIC_API_BASE_URL` is a legacy API proxy fallback. Hosted Vercel production/preview builds require `API_PROXY_TARGET`; hosted targets must use HTTPS. The rewrite is generated at build time.

### Android

The patient app uses the Gradle property `API_BASE_URL` for debug builds; release builds use the HTTPS API URL defined in [`app/build.gradle.kts`](../../apps/patient_mobile/app/build.gradle.kts). The watch has no API URL because uploads are phone-mediated. No `.env` file is required by the ML service.

## Deployment procedures

### Doctor dashboard

Import the repository into Vercel with root directory `apps/doctor_dashboard` and the Next.js preset. Set `API_PROXY_TARGET` to the intended API base (the app README documents the public API origin). Set API `FRONTEND_ORIGIN` to the exact deployed dashboard origin. Redeploy after changing the proxy target. Verify `/backend/health`, clinician sign-in and refresh across a page reload using synthetic accounts.

### API and PostgreSQL

The dashboard deployment guide describes API environment configuration on Render and PostgreSQL through the configured `DATABASE_URL` (Neon tooling is in the API dependencies). Set strong independent JWT secrets, `NODE_ENV=production`, `DEMO_MODE=false`, exact `FRONTEND_ORIGIN`, and appropriate doctor-signup policy. Enable Gemini/B2 only when their credentials and provider handling have been reviewed. Review/back up before running forward-only `npm run db:migrate`; there is no automatic production migration procedure in this repository.

### Android beta

Phone and watch are separate manual workflows: [phone](../../.github/workflows/android-phone.yml), [watch](../../.github/workflows/android-watch.yml). Each invokes the reusable [`android-release.yml`](../../.github/workflows/android-release.yml), which validates a positive beta number, uses Temurin Java 17 and Android SDK/build tools 37/36, runs `:app:test :app:assembleRelease`, and uploads an unsigned APK artifact. On `main`, the publish job signs/verifies with the `android-beta` GitHub environment and publishes a numbered GitHub Release plus checksum. The workflows require signing secrets/environment variables; their names and setup helper are documented in [`patient_mobile/README.md`](../../apps/patient_mobile/README.md). Never put signing values in tracked docs.

Currently verified releases: [phone beta 3](https://github.com/Hellkryptonium/glycotwin/releases/tag/android-phone-beta-3) and [watch beta 1](https://github.com/Hellkryptonium/glycotwin/releases/tag/android-watch-beta-1). The `/download` page dynamically discovers releases; direct APK URLs may change with later tags.

## External services

| Service | Purpose / condition |
| --- | --- |
| PostgreSQL / Neon-compatible connection | Persist app data; configured by `DATABASE_URL` |
| Google Gemini | Optional chat, image review and live voice; API server only |
| Backblaze B2 S3-compatible endpoint | Optional private media storage and short-lived signed URLs |
| Android Health Connect | User-authorized local glucose records read on phone |
| Google Play Services Wearable | Paired watch-phone Data Layer |
| GitHub Actions / Releases | Android CI, signing and beta APK distribution |
| Hugging Face Pima mirror / CDC NHANES files | Research data sources, not product integrations |