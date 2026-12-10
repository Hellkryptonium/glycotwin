# Development guide

## Local services

This guide targets macOS/Linux shells. Start PostgreSQL, configure the API from `apps/api/.env.example`, then run API migrations and `npm run dev`. Start the doctor dashboard with its `.env.example` proxy configuration. Run either Android Gradle project from Android Studio or its wrapper. See the [indexed developer guides](../guides/README.md) for exact setup, emulator and research workflows.

The API defaults to port `5050`; dashboard development normally runs at `http://localhost:3000`. Set `FRONTEND_ORIGIN` to that exact origin. Android Emulator clients can reach the host API at `http://10.0.2.2:5050/api/v1/`.

## Validation

```bash
cd apps/api && npm ci && npm run typecheck && npm test && npm run build
cd ../doctor_dashboard && npm ci && npm run typecheck && npm run lint && npm run build
cd ../patient_mobile && ./gradlew :app:testDebugUnitTest :app:assembleDebug
cd ../wearable && bash ../patient_mobile/gradlew :app:testDebugUnitTest :app:assembleDebug
cd ../ml-service && python -m pytest
```

Individual working directories matter; run commands from the relevant project root. See the [testing guide](../testing/README.md) for integration prerequisites and suite scope.

Do not commit `.env` files, generated build outputs, datasets, model artifacts, APKs, local databases, signing credentials or patient-level data. Keep migrations, lockfiles, Gradle wrappers and sanitized `.env.example` files tracked. Private operational notes live only in git-ignored `docs/private/`.
