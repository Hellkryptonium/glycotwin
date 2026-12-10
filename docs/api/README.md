# API contracts

The Express API uses JSON envelopes `{ "success": true, "data": ... }` for success. Most routes are under `/api/v1`; clinician AI routes and its WebSocket are under `/api/ai`. Request validation is implemented with Zod in each owning module. See the [API overview](api-overview.md), [`createRoutes`](../../apps/api/src/routes/index.ts), and [`app.ts`](../../apps/api/src/app.ts).

## Route inventory

| Group | Routes | Access / notes |
| --- | --- | --- |
| Health | `GET /health`, `/api/v1/health`; `GET /health/ready`, `/api/v1/health/ready` | Liveness and database readiness |
| Auth | `POST /api/v1/auth/register/doctor`, `/register/patient`, `/login`, `/refresh`, `/logout`; `GET /me`; `PUT /account/password`; `DELETE /account` | Auth endpoints; account changes require current password where applicable |
| Doctor profile | `GET`, `PUT /api/v1/doctor/profile` | Authenticated clinician; verification status is server-controlled |
| Invitations/relationships | `GET /api/v1/doctor/patients/search?email=...`; `POST /doctor/invitations`; `GET /doctor/patients`; `GET /patient/invitations`; `POST /patient/invitations/:id/respond`; `POST /patient/relationships/:id/revoke` | Verified doctor creates invitations; patient accepts/declines/revokes; invitation alone gives no access |
| Patient profiles | `GET`, `PUT /api/v1/patient/profile`; `GET /doctor/patients/:patientId/profile` | Patient owns writes; doctor read requires verified role and active relationship |
| Glucose | `POST`, `GET /api/v1/patient/glucose-readings`; `GET`, `PUT`, `DELETE /patient/glucose-readings/:id`; `GET /doctor/patients/:patientId/glucose-readings` | Patient CRUD; verified connected doctor read-only |
| Imports/activity | `POST /api/v1/patient/glucose-readings/import`; `POST /patient/device-activity`; `POST /patient/glucose-readings/replay` | Authenticated patient; replay has additional local-only restrictions |
| Analytics | `GET /api/v1/patient/analytics/glucose`; `GET /doctor/patients/:patientId/analytics/glucose` | Query `range=7d|30d|90d` or a paired `from`/`to`; descriptive, read-only |
| Timeline | `GET /api/v1/patient/timeline`; `GET /doctor/patients/:patientId/timeline` | `from`, `to`, `source`, `page`, `limit`; doctor relationship enforced |
| Lifestyle | `POST`, `GET /api/v1/patient/lifestyle/{meals,activities,sleep,symptoms}`; `GET /patient/lifestyle/timeline`; `GET`, `PATCH`, `DELETE /patient/lifestyle/:id`; `GET /doctor/patients/:patientId/lifestyle/timeline` | Patient-owned records; doctor read-only through active relationship |
| Medications | `POST`, `GET /api/v1/patient/medications`; `GET`, `PATCH`, `DELETE /patient/medications/:id`; `POST /:id/discontinue`; `GET`, `POST /:id/doses`; `PATCH /:id/doses/:doseId`; doctor read routes under `/doctor/patients/:patientId/medications` | Patient manages; connected doctor read-only |
| Care | `GET /api/v1/patient/care`; `GET /doctor/patients/:patientId/care`; `POST /doctor/patients/:patientId/care/items`; `PUT /doctor/patients/:patientId/care/items/:id`; `POST /patient/visit-briefs`; `DELETE /patient/visit-briefs/:id` | Shared goals/follow-ups; patient chooses and can withdraw visit brief |
| Clinician AI | `POST /api/ai/chat`; `GET`, `POST /api/ai/conversations`; `GET /api/ai/conversations/:id`; `POST /api/ai/conversations/:id/messages`; `POST /api/ai/live/tickets` | Verified clinician, active auth; rate-limited; requires AI provider configuration |
| Patient AI | `GET`, `POST /api/v1/patient/ai/conversations`; `GET /:id`; `POST /:id/messages` | Authenticated active patient; rate-limited message/create calls; optional Gemini |
| Media | `POST /api/v1/media/uploads`, `/uploads/inline`; `POST /assets/:id/complete`; `GET /assets/:id/url`; `POST /assets/:id/attach-profile-photo` | Authenticated owner; optional B2; purpose/type/size validation and expiring signed URLs |

The dashboard uses `/backend/...` browser URLs; Next rewrites those to the API. The full route registration is in [`routes/index.ts`](../../apps/api/src/routes/index.ts), with source links by module in [backend modules](../backend/modules/README.md).

## Representative payloads

Synthetic manual reading (API accepts a decimal string, ISO timestamp with offset, unit and context):

```json
{
  "value": "112.5",
  "unit": "mg/dL",
  "measuredAt": "2026-01-15T08:30:00Z",
  "context": "BEFORE_MEAL",
  "notes": "Synthetic example"
}
```

Health Connect import; stable `externalId` makes retries idempotent. Do not copy real device-origin identifiers into documentation:

```json
{
  "readings": [{
    "externalId": "synthetic-record-001",
    "value": "112.5",
    "unit": "mg/dL",
    "measuredAt": "2026-01-15T08:30:00Z",
    "deviceOrigin": "example.synthetic.source"
  }]
}
```

Invitation response is `{ "action": "accepted" }` or `{ "action": "declined" }`. The `action` schema is defined in [`connection.schema.ts`](../../apps/api/src/modules/connections/connection.schema.ts). Responses use the success envelope; pagination and resource fields are defined in the corresponding route schemas/DTOs.

Glucose constraints: value must be greater than zero and at most 1000, decimal precision is at most four places, timestamps cannot be in the future, and units are `mg/dL` or `mmol/L`. Context is `FASTING`, `BEFORE_MEAL`, `AFTER_MEAL`, or `RANDOM`. See [`glucose.schema.ts`](../../apps/api/src/modules/health-records/glucose.schema.ts). Analytics do not convert mixed units and exclude `REPLAY` source records.

## Gemini Live WebSocket

The client first obtains an opaque, one-use ticket from `POST /api/ai/live/tickets`, then connects to `ws(s)://<api-origin>/api/ai/live?ticket=...`. The browser does not receive the Gemini key. Ticket expiry is 60 seconds; production checks the exact `Origin` against `FRONTEND_ORIGIN`. The dashboard uses `NEXT_PUBLIC_LIVE_WS_URL` because the Next HTTP proxy does not handle WebSocket upgrades.

Client JSON messages:

```json
{ "type": "start", "conversationId": "<conversation-uuid>" }
{ "type": "audio", "data": "<base64-pcm-16khz>" }
{ "type": "audio_end" }
{ "type": "stop" }
```

The gateway accepts audio only after `start`; payloads are size-limited. Server messages include `ready`, `transcript` (`role`, `text`, `finished`), `audio` (`data`, `mimeType`), `text`, `interrupted`, `saved_message`, `error` and `closed`. This protocol is implemented in [`ai-live.gateway.ts`](../../apps/api/src/modules/ai/ai-live.gateway.ts); it is not a general public WebSocket API.

## Errors and provider behavior

Validation and authorization failures use the centralized error middleware. AI provider failures are normalized to service errors; provider diagnostics are sanitized. AI routes are disabled unless `AI_ENABLED=true` and `GEMINI_API_KEY` is configured. Media calls return `MEDIA_DISABLED` when storage is unconfigured. See [environment and deployment](../infrastructure/README.md).