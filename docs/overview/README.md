# System overview

GlycoTwin is a connected diabetes care-record prototype. The authenticated care product consists of the patient Android app, doctor Next.js dashboard, Express API and PostgreSQL. The Wear OS companion sends readings/activity through the paired phone. The FastAPI Pima classifier and NHANES experiments are separate research work and do not feed care workflows.

## Components

| Component | Ownership and implementation | Source of truth |
| --- | --- | --- |
| API | Express 5 modular monolith; auth, validation, authorization, consent, audit and data access | [`app.ts`](../../apps/api/src/app.ts), [`src/modules`](../../apps/api/src/modules) |
| Doctor dashboard | Next.js 14 Pages Router; same-origin proxy, browser access-token memory and refresh cookie | [`pages`](../../apps/doctor_dashboard/src/pages), [`next.config.mjs`](../../apps/doctor_dashboard/next.config.mjs) |
| Patient app | Kotlin/Compose; Retrofit, Coroutines/Flow, Android Keystore and local Health Connect client | [`patient_mobile/app/src/main`](../../apps/patient_mobile/app/src/main) |
| Wear OS | Android companion sharing data through Google Play Services Wearable Data Layer | [`wearable/app/src/main`](../../apps/wearable/app/src/main) |
| Research service | FastAPI Model A serving generated Pima artifacts; not called by the care API | [`main.py`](../../apps/ml-service/app/main.py) |
| NHANES research | Offline experiment code and retained reports; no production API integration | [`NHANES experiment index`](../../apps/ml-service/experiments/nhanes/README.md) |

## Technology and integrations

| Technology | Declared version | Purpose / source |
| --- | --- | --- |
| Express | `^5.3.0` | HTTP API and middleware; [`apps/api/package.json`](../../apps/api/package.json) |
| TypeScript | API `^7.0.2`, dashboard `^5.7.2` | API and web typechecking; package manifests |
| Drizzle ORM / Kit | `^0.45.4` / `^0.31.11` | PostgreSQL schema, queries and migrations; API manifest and [`drizzle.config.ts`](../../apps/api/drizzle.config.ts) |
| Zod | `^4.6.7` | Runtime environment and request validation; API manifest and feature schemas |
| Next.js / React | `^14.2.30` / `^18.3.1` | Doctor dashboard Pages Router; [`dashboard package`](../../apps/doctor_dashboard/package.json) |
| TanStack Query / Axios / Zustand | `^5.90.5` / `^1.12.2` / `^5.0.8` | Remote state, HTTP and client auth state; dashboard manifest |
| Kotlin / Android Gradle Plugin | `2.2.10` / `9.5.1` | Android and wearable builds; each app's `gradle/libs.versions.toml` |
| Retrofit / Gson / Coroutines | `2.11.0` / `2.11.0` / `1.10.2` | Patient API transport and async state; [`mobile catalog`](../../apps/patient_mobile/gradle/libs.versions.toml) |
| Health Connect client | `1.1.0` | Explicitly permissioned glucose read/import; [`patient_mobile/app/build.gradle.kts`](../../apps/patient_mobile/app/build.gradle.kts) |
| Wearable Data Layer | `19.0.0` | Paired watch-phone messages; mobile and [`wearable catalogs`](../../apps/wearable/gradle/libs.versions.toml) |
| FastAPI / scikit-learn / XGBoost | `0.162.0` / `1.9.1` / `3.4.1` | Independent ML prototype; [`requirements.txt`](../../apps/ml-service/requirements.txt) |

Versions shown are declared package/catalog versions, not a complete transitive lockfile report. npm lockfiles and Gradle wrapper/catalogs are authoritative for reproducible installs.

Optional/conditional integrations: Google Gemini through `@google/genai` when `AI_ENABLED=true`; Backblaze B2 through the AWS S3-compatible SDK when all B2 settings are configured; GitHub Releases for tester APK distribution. Neon/PostgreSQL connection packages are present in the API; no public claim is made about database tenancy or deployment details.

## Boundaries

- An invitation is not access. An active relationship after patient acceptance gates doctor reads.
- Glucose analytics are descriptive and exclude replay readings; mixed units are not silently converted.
- Health Connect and watch sharing are separately opt-in. The watch does not directly authenticate to the API.
- AI and ML outputs are advisory research/software outputs, not diagnosis or treatment. The Pima model is not used by the connected care workflow.
- Replay is synthetic and server-restricted to development, demo mode, a local database and `@example.test` accounts.

See [architecture](../architecture/README.md), [API contracts](../api/README.md), and [project status](../project/README.md).