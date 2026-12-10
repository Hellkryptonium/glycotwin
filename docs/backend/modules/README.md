# Backend modules

The API is a modular monolith. [`createApp`](../../../apps/api/src/app.ts) composes modules and shared security middleware; [`createRoutes`](../../../apps/api/src/routes/index.ts) mounts versioned REST routes. Feature boundaries use routes/controllers, Zod schemas, services and repositories where appropriate. Source and tests are authoritative.

## Module map

| Module | Responsibility and notable implementation | Tests / sources |
| --- | --- | --- |
| `auth` | Registration, login, refresh rotation, logout, sessions, password/account changes; password hashing and JWT/session checks | [`auth.routes.ts`](../../../apps/api/src/modules/auth/auth.routes.ts), [`auth.service.ts`](../../../apps/api/src/modules/auth/auth.service.ts), [`auth.test.ts`](../../../apps/api/tests/auth.test.ts) |
| `connections` | Exact-email doctor search, invitations, patient response/revoke, active relationship access | [`connection.routes.ts`](../../../apps/api/src/modules/connections/connection.routes.ts), [`connections.test.ts`](../../../apps/api/tests/connections.test.ts) |
| `patients`, `doctors` | Patient and clinician profiles; care goals/follow-ups and patient-selected visit briefs | [`profile.service.ts`](../../../apps/api/src/modules/patients/profile.service.ts), [`care.routes.ts`](../../../apps/api/src/modules/patients/care.routes.ts) |
| `health-records` | Manual glucose CRUD, descriptive analytics, Health Connect imports, device activity and unified timeline | [`glucose.service.ts`](../../../apps/api/src/modules/health-records/glucose.service.ts), [`analytics.service.ts`](../../../apps/api/src/modules/health-records/analytics.service.ts), [`device-records.routes.ts`](../../../apps/api/src/modules/health-records/device-records.routes.ts) |
| `lifestyle` | Patient-owned meal, activity, sleep and symptom entries; relationship-checked clinician read | [`lifestyle.module.ts`](../../../apps/api/src/modules/lifestyle/lifestyle.module.ts) |
| `medications` | Patient-owned medication and dose history; doctor read through active relationship | [`medication.module.ts`](../../../apps/api/src/modules/medications/medication.module.ts) |
| `ai` | Doctor chat/conversations and Gemini Live relay; patient conversation and image review | [`ai.service.ts`](../../../apps/api/src/modules/ai/ai.service.ts), [`patient-ai.service.ts`](../../../apps/api/src/modules/ai/patient-ai.service.ts), [`ai-live.gateway.ts`](../../../apps/api/src/modules/ai/ai-live.gateway.ts) |
| `media` | Asset ownership, upload validation, storage URLs and completion checks | [`media.service.ts`](../../../apps/api/src/modules/media/media.service.ts), [`media.routes.ts`](../../../apps/api/src/modules/media/media.routes.ts) |
| `health` | Liveness and readiness endpoints | [`health.routes.ts`](../../../apps/api/src/modules/health/health.routes.ts) |

## Significant behavior

- `createRequireAuth`, `createRequireActiveAuth`, `createRequireRole`, and `createRequireVerifiedDoctor` in [`auth.middleware.ts`](../../../apps/api/src/middleware/auth.middleware.ts) separate identity, active-session and role/verification gates.
- Connection acceptance creates the relationship in the consent transaction; the database trigger in [`0001_chunky_warstar.sql`](../../../apps/api/drizzle/0001_chunky_warstar.sql) rejects relationship rows without a matching accepted invitation.
- `analytics.service.ts` delegates to read-only aggregate queries; UTC buckets and source filtering are in [`analytics.repository.ts`](../../../apps/api/src/modules/health-records/analytics.repository.ts). Replay values are excluded.
- Device import uses stable external identifiers and database uniqueness to count inserted versus duplicate records. The API preserves measurement time separately from receipt time.
- `device-records.routes.ts` gates replay to development + demo mode + loopback database + `@example.test`; the phone and watch UI marking a value simulated is not itself the security boundary.
- `AiLiveGateway` mints one-time 60-second tickets, validates the production origin and relays audio/transcripts server-side. The Gemini key is not sent to the browser. The WebSocket protocol is documented in the [API guide](../../api/README.md#gemini-live-websocket).
- The patient AI service selects bounded server-authorized health context, persists user and assistant messages, and writes audit events. It sends message/image content and selected context to Gemini when enabled; see [security notes](../../security/README.md#ai-and-third-party-processing).

## Shared middleware and configuration

[`app.ts`](../../../apps/api/src/app.ts) configures Helmet, exact-origin CORS, bounded JSON parsing, Pino redaction, request IDs, a global rate limit and error/not-found middleware. [`env.ts`](../../../apps/api/src/config/env.ts) validates required settings, blocks demo mode in production, requires Gemini credentials when AI is enabled, and requires B2 credentials as a complete set.

The API dependency list and current declared versions are in [`apps/api/package.json`](../../../apps/api/package.json). Focused test coverage is under [`apps/api/tests`](../../../apps/api/tests).