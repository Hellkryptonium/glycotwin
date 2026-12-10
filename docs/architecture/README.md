# Architecture

GlycoTwin uses a backend-centered access boundary: the browser reaches Express through a same-origin Next.js proxy, while Android calls the API directly. The paired Wear OS client shares data only with the phone. PostgreSQL stores care data. Optional Gemini and Backblaze integrations are server-side. The independent Python research service is outside this trust boundary.

- [System/data-flow diagram](system-architecture.md)
- [API contracts and authorization](../api/README.md)
- [Database entities and migrations](../database/README.md)
- [Deployment topology and release automation](../infrastructure/README.md)
- [Security controls and limitations](../security/README.md)