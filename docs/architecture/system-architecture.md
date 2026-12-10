# System architecture

## Runtime and trust boundaries

```mermaid
flowchart LR
  subgraph Product[Authenticated patient-care product]
    Browser[Doctor browser]
    Web[Next.js dashboard]
    Phone[Patient Android app]
    Watch[Wear OS companion]
    API[Express API<br/>/api/v1]
    DB[(PostgreSQL)]
    Health[Health Connect]
    Gemini[Gemini API<br/>optional]
    Storage[Backblaze B2<br/>optional]
    Browser -->|same-origin /backend| Web
    Web -->|Next rewrite| API
    Phone -->|authenticated HTTPS| API
    Health -->|permissioned glucose read| Phone
    Phone <-->|opt-in Data Layer| Watch
    API <-->|Drizzle ORM| DB
    API -.->|AI calls / Live relay| Gemini
    API -.->|short-lived signed URLs| Storage
  end

  subgraph Research[Isolated research]
    ML[FastAPI Pima Model A]
    Dataset[(Local Pima CSV<br/>generated model artifacts)]
    NHANES[NHANES experiment code<br/>and reports]
    ML --> Dataset
    NHANES -.->|offline; no production API link| ML
  end

  Actions[GitHub Actions] -->|manual build/test/sign/publish| Phone
  Actions -->|manual build/test/sign/publish| Watch
```

The phone is the authenticated bridge for watch activity. The watch does not send records directly to Express. The Health Connect and watch sharing controls are separate user choices. Gemini and B2 are optional integrations. NHANES scripts/artifacts are not called by either API.

## Consent sequence

```mermaid
sequenceDiagram
  actor Doctor
  participant API as Express API
  participant DB as PostgreSQL
  actor Patient
  Doctor->>API: Search patient / create invitation
  API->>DB: Save pending invitation
  Patient->>API: List invitations
  Patient->>API: Accept invitation
  API->>DB: Transaction: accept + create relationship
  Note over API,DB: Trigger checks accepted invitation and matching doctor/patient
  Doctor->>API: Read connected patient record
  API->>DB: Verify active relationship and query record
  Patient->>API: Revoke relationship (optional)
  API->>DB: Mark relationship revoked and retain history
```

An invitation is not authorization. Doctors need verified clinician status and a currently active relationship for patient reads. API source: [`app.ts`](../../apps/api/src/app.ts), [`connection.routes.ts`](../../apps/api/src/modules/connections/connection.routes.ts), [`care.routes.ts`](../../apps/api/src/modules/patients/care.routes.ts). Schema trigger: [`0001_chunky_warstar.sql`](../../apps/api/drizzle/0001_chunky_warstar.sql).

## Component responsibilities

- **Next.js dashboard:** pages, client data state, browser session proxy and clinician workflows. See [frontend guide](../frontend/README.md).
- **Kotlin patient app:** account, patient data entry, Health Connect permission/import, explicit sharing controls and phone-mediated wearable uploads. See [mobile guide](../mobile/README.md).
- **Express API:** validation, session/auth, consent, audit events, record ownership/relationship access and external provider calls. See [backend modules](../backend/modules/README.md) and [API contracts](../api/README.md).
- **PostgreSQL:** canonical user/profile, relationship, record, care and conversation storage. See [database guide](../database/README.md).
- **FastAPI research service:** educational Pima classifier; model files must be generated locally. See [ML research](../ml/README.md).

## Deployment references

The dashboard repository instructions target Vercel with root `apps/doctor_dashboard`; its proxy targets the API. API environment guidance is in the dashboard README and [infrastructure page](../infrastructure/README.md). Android release workflows are manually dispatched and distinct for phone and watch. Public service/release verification is time-sensitive and recorded in [project status](../project/README.md).