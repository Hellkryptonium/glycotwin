# Testing and validation

Test source remains in each application. Run from that app directory. A successful unit/build check does not verify a hosted deployment, provider account, clinical validity or end-to-end consent workflow with live accounts.

## API

Vitest + Supertest; coverage includes app/middleware, auth, connections, profile, glucose, analytics, lifestyle, medication and AI services/routes. The suite is designed to run without PostgreSQL; [`device-records.integration.test.ts`](../../apps/api/tests/device-records.integration.test.ts) is an opt-in PostgreSQL-backed integration test.

```bash
cd apps/api
npm ci
npm run typecheck
npm test
npm run build
```

The API tests do not need a reachable PostgreSQL server, but module construction reads required environment settings. Supply test-only values (never production credentials), for example `NODE_ENV=test`, a disposable `DATABASE_URL`, 32-character dummy JWT secrets and `FRONTEND_ORIGIN=http://localhost:3000`.

## Doctor dashboard

TypeScript typecheck, Next production build and the manifest's `next lint` command:

```bash
cd apps/doctor_dashboard
npm ci
npm run typecheck
npm run lint
npm run build
```

There is no dedicated frontend unit-test script in the package manifest.

## Android and Wear OS

Each project uses its checked-in Gradle wrapper. Unit tests include app-level format/state tests; wearable has local `WatchSyncStateTest` plus an Android instrumentation example. Device/emulator tests require the Android SDK and relevant emulator/device.

```bash
cd apps/patient_mobile
./gradlew :app:testDebugUnitTest :app:assembleDebug

cd ../wearable
bash ../patient_mobile/gradlew :app:testDebugUnitTest :app:assembleDebug
```

Release CI uses Java 17 and additionally runs `:app:test :app:assembleRelease` for each product. It requires the Android SDK packages selected by [`android-release.yml`](../../.github/workflows/android-release.yml).

## ML service and experiments

```bash
cd apps/ml-service
python -m pytest
python -m pytest experiments/nhanes/tests
```

The Pima service tests validate schema/inference behavior; model endpoints need generated artifacts. NHANES tests are isolated and data-dependent tests may require downloading official public-use files. Generated artifacts and participant-level data are ignored and should remain local.

## Documentation checks

The source repo has no Markdown lint or Mermaid CI workflow. Before publishing, verify relative Markdown links and image paths, render fenced Mermaid diagrams in GitHub-compatible Mermaid, and review all images for names/health data. This task's validation results are reported separately in its completion summary.