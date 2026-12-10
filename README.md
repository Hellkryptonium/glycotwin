<p align="center">
  <strong style="font-size:2em">GlycoTwin</strong>
</p>
<p align="center">A connected diabetes digital-twin platform.</p>

<p align="center">
  <a href="https://glycotwin.me">Website</a> |
  <a href="https://api.glycotwin.me/health">API health</a> |
  <a href="https://glycotwin.me/download">Android downloads</a> |
  <a href="https://github.com/Hellkryptonium/glycotwin/releases/tag/android-phone-beta-3">Phone beta</a> |
  <a href="https://github.com/Hellkryptonium/glycotwin/releases/tag/android-watch-beta-1">Wear OS beta</a> |
  <a href="docs/README.md">Documentation</a>
</p>

> Demo video: not published yet.

<p align="center">
  <a href="https://glycotwin.me"><img src="docs/public/doctor_dashboard.png" width="100%" alt="GlycoTwin website preview" /></a>
</p>

## Overview

GlycoTwin connects a patient-owned health record with a clinician workspace through explicit, revocable consent. The product combines a Kotlin Android patient app, a Next.js doctor dashboard, and a TypeScript API backed by PostgreSQL. A separate Python service hosts an educational Pima classification experiment; it is not connected to the care workflow.

## Implemented capabilities

- **Accounts and access:** doctor and patient registration/sign-in, short-lived access tokens, rotating refresh sessions, account security settings, and consent-based doctor invitations and revocation.
- **Health records:** patient glucose entry and history, descriptive glucose analytics, medication/dose and lifestyle tracking, a shared timeline, care goals/follow-ups, and patient-selected visit briefs.
- **Connected data:** opt-in Health Connect glucose import; optional, separately controlled phone/watch sharing of the latest glucose reading and watch activity.
- **AI assistance:** optional Gemini-powered patient conversations and image review, clinician chat, and clinician voice sessions. AI is not a diagnosis or treatment service.
- **Media:** optional private S3-compatible object storage through Backblaze B2 with short-lived signed upload/download URLs.
- **Release automation:** separate manually dispatched Android phone and Wear OS beta workflows build, test, sign and publish APKs.

Status detail and verification boundaries are in [project status](docs/project/README.md).

## Architecture

```mermaid
flowchart LR
  subgraph Care[Authenticated patient-care workflow]
    P[Patient Android app]
    W[Wear OS companion]
    D[Doctor Next.js workspace]
    API[Express API<br/>authentication, consent, validation]
    DB[(PostgreSQL<br/>Drizzle schema and migrations)]
    HC[Android Health Connect]
    GEN[Google Gemini API<br/>optional AI provider]
    B2[Backblaze B2<br/>optional private media]
    P <-->|opt-in Data Layer sync| W
    HC -->|patient-authorized glucose import| P
    P -->|HTTPS JSON /api/v1| API
    D -->|same-origin /backend proxy| API
    W -.->|activity is relayed by phone| P
    API <--> DB
    API -.->|optional patient/doctor AI| GEN
    API -.->|signed object URLs| B2
  end

  subgraph Research[Separate research service]
    ML[FastAPI Model A]
    PD[(Local Pima dataset<br/>and generated artifacts)]
    NH[NHANES experiment code<br/>and reports]
    ML --> PD
    NH -.->|offline experiment; not wired to API| ML
  end

  CI[GitHub Actions<br/>phone and watch release workflows]
  CI -->|build, test, sign, publish APKs| P
  CI -->|build, test, sign, publish APKs| W
```

The NHANES work is an offline research experiment. Neither it nor the Pima classifier is used for patient care or clinical decisions.

## Screenshots

The web preview above is a public landing-page capture. The Android and Wear OS captures below are placeholders, not fabricated product screens. Replace them only with reviewed captures from synthetic demo accounts.

<table>
  <tr>
    <td align="center"><strong>Web</strong><br><img src="docs/public/doctor_dashboard.png" width="100%" alt="GlycoTwin web experience" /></td>
    <td align="center"><strong>Android</strong><br><img src="docs/public/android-screenshot-pending.svg" width="220" alt="Android screenshot pending review" /></td>
    <td align="center"><strong>Wear OS</strong><br><img src="docs/public/wear-os-screenshot-pending.svg" width="220" alt="Wear OS screenshot pending review" /></td>
  </tr>
</table>

## ML research

- **Pima:** a 768-row educational classification experiment. Zero sentinels in selected measurements are imputed inside training folds; Logistic Regression and XGBoost are compared with stratified five-fold training CV, then the selected model is evaluated once on a stratified 20% holdout at a fixed 0.5 cutoff. Its generated metrics are not present in this checkout, so no Pima score is repeated here.
- **NHANES 2017-2018:** separate cross-sectional experiments with distinct targets, cohort construction and reports. The corrected fasting-eligible primary cohort has 1,823 participants (115 positive); its holdout has 455 participants (27 positive). Random Forest reached ROC-AUC 0.799 and average precision 0.178, but a training-selected sensitivity-oriented threshold yielded 96.3% sensitivity, 29.7% specificity and 8.0% precision on that small holdout. The research report concludes that no classifier is suitable for user-facing assessment.

These are exploratory, unweighted model evaluations, not clinical validation, future-onset prediction, diagnostic accuracy or clinical effectiveness. See the [research index](docs/ml/README.md) and its linked original reports for methods and caveats.

## Technology

| Area | Main technologies |
| --- | --- |
| API | Node.js, TypeScript, Express 5, Zod, Drizzle ORM, PostgreSQL |
| Doctor workspace | Next.js 14, React 18, TanStack Query, Axios, Zustand, Tailwind CSS |
| Patient app | Kotlin, Jetpack Compose, Retrofit, Coroutines/Flow, Health Connect |
| Watch | Android / Wear OS, Google Play Services Wearable Data Layer |
| Research | Python, FastAPI, pandas, NumPy, scikit-learn, XGBoost |
| Integrations | Gemini, optional Backblaze B2, GitHub Actions |

Pinned and declared dependency versions are documented in [technology and integrations](docs/overview/README.md#technology-and-integrations).

## Repository and quick start

```text
apps/api/                 Express API, Drizzle schema, migrations and Vitest tests
apps/doctor_dashboard/    Next.js clinician workspace
apps/patient_mobile/      Kotlin Android patient app
apps/wearable/            Wear OS companion
apps/ml-service/          FastAPI Pima service and separate NHANES experiments
docs/                     Indexed engineering documentation and reviewed assets
.github/workflows/        Android phone/watch beta release automation
```

Prerequisites: Node.js/npm, PostgreSQL, Python 3.11+, and Android Studio with the Android SDK for mobile builds.

```bash
cd apps/api
npm ci
cp .env.example .env
# Set DATABASE_URL, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET and FRONTEND_ORIGIN.
npm run db:migrate
npm run dev
```

In separate terminals, run the web app with `cd apps/doctor_dashboard && npm ci && cp .env.example .env.local && npm run dev`. Open either Android project in Android Studio, or follow the [local development guide](docs/guides/README.md). API migrations require a local PostgreSQL database; the ML service has its own dataset/artifact setup and is not required for the care workflow.

## Documentation

Start at the [documentation index](docs/README.md). It links the architecture, backend modules, API contracts, frontend, mobile, wearable, ML research, database, infrastructure, security, testing, benchmarks, setup guides, project status and assets.

## Status and disclaimer

The hosted web experience, API health endpoint, phone beta 3 and watch beta 1 were reachable when this README was reviewed. The API root returns 404; use its health endpoint. The ML host did not return verifiable page content and is not presented as an operational public service. The Android releases are tester builds and explicitly use synthetic data.

GlycoTwin is a software project, not a clinically validated medical device. It must not be used to diagnose, treat, screen for, or make medical decisions about diabetes. AI responses and research outputs are not clinical advice. Contributors and repository history are listed on [GitHub](https://github.com/Hellkryptonium/glycotwin/graphs/contributors).