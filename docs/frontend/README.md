# Doctor dashboard

The dashboard is a Next.js 14 Pages Router application for clinicians. It handles clinician account flows, patient search/invitations, connected patient review, care planning and optional Gemini assistance. Pages are under [`src/pages`](../../apps/doctor_dashboard/src/pages); reusable layouts, timeline and AI workspace are under [`src/components`](../../apps/doctor_dashboard/src/components).

## Structure and state

- `pages/` owns route-level screens including `/`, `/dashboard`, `/patients`, `/patients/[patientId]`, `/ai`, `/settings`, auth and `/download`.
- `services/` owns Axios API calls for auth, patient data, invitations, AI and media; [`api.ts`](../../apps/doctor_dashboard/src/services/api.ts) handles bearer access-token refresh behavior.
- `queries/` wraps server state with TanStack Query; `stores/` holds client state with Zustand; `types/` defines API-facing TypeScript types.
- `providers/` and `pages/_app.tsx` install app-level providers. CSS modules and shared styles are in `styles/` and alongside page/component modules.

The public download page reads GitHub Releases at request time, finds the latest matching phone/watch beta tags and links the APK assets. It can fail closed to an unavailable state if GitHub cannot be reached: [`download.tsx`](../../apps/doctor_dashboard/src/pages/download.tsx).

## API proxy and configuration

In browsers, app services call same-origin `/backend`. [`next.config.mjs`](../../apps/doctor_dashboard/next.config.mjs) rewrites `/backend/*` to `API_PROXY_TARGET` (fallback `NEXT_PUBLIC_API_BASE_URL`) and `/backend/ai/*` to the API's `/api/ai/*`. Hosted production/preview builds require an HTTPS target without embedded credentials/query/fragment. The live WebSocket is configured separately as `NEXT_PUBLIC_LIVE_WS_URL` because the HTTP rewrite does not proxy upgrade requests.

The browser retains the short-lived access token in memory. Refresh uses the API's `HttpOnly`, `SameSite=Strict` cookie through the proxy. The API's exact `FRONTEND_ORIGIN` must match the browser origin.

## Implemented and conditional

- Patient timeline, glucose descriptive trends, medications/doses, lifestyle, profile, goals, follow-ups and shared visit briefs are backed by API routes; doctor reads require an active relationship.
- Clinician AI chat and persisted conversation flows are available when the API AI feature/provider is enabled. Live audio additionally requires browser microphone permission and the explicit WebSocket origin.
- UI screenshots in [assets](../assets/README.md) are selected to avoid names or patient-record details. Review any new capture for synthetic-only data before publication.

## Dependencies and commands

Declared direct dependencies: Next.js `^14.2.30`, React/React DOM `^18.3.1`, TanStack Query `^5.90.5`, Axios `^1.12.2`, Zustand `^5.0.8`, Tailwind `^3.4.17`, TypeScript `^5.7.2`; see [`package.json`](../../apps/doctor_dashboard/package.json).

```bash
cd apps/doctor_dashboard
npm ci
cp .env.example .env.local
npm run typecheck
npm run build
npm run dev
```

The manifest provides `lint: next lint`; run it where the installed Next/ESLint setup supports the command. See [infrastructure](../infrastructure/README.md) for deployment configuration.