# Database

PostgreSQL is accessed through Drizzle ORM. Definitions live in [`apps/api/src/db/schema`](../../apps/api/src/db/schema); generated SQL is in [`apps/api/drizzle`](../../apps/api/drizzle). The migration journal under `drizzle/meta/` records ordering. See the [schema detail](../database-schema.md) for relationships, indexes, constraints and application invariants.

## Migration history

Apply forward migrations with `cd apps/api && npm run db:migrate` after reviewing the SQL and taking an appropriate backup. Do not edit an applied migration or run unreviewed migrations against production.

| Migration | Purpose |
| --- | --- |
| `0000_blue_vulture.sql` | Users, doctor/patient profiles, invitations, relationships, refresh tokens, audit logs; core foreign keys and partial uniqueness |
| `0001_chunky_warstar.sql` | Relationship/invitation consistency checks, role/profile alignment triggers and status constraints |
| `0002_melted_baron_strucker.sql` | Allow incomplete doctor/patient profile fields while onboarding |
| `0003_powerful_skin.sql` | Patient-owned glucose readings and query indexes |
| `0004_strong_dark_phoenix.sql` | Patient lifestyle entries and indexes |
| `0005_sour_wasp.sql` | Medication and medication dose records |
| `0006_meal_carbohydrates.sql` | Nullable carbohydrate estimate for meal entries and range/type constraint |
| `0007_device_records.sql` | Device activity, external import identity/origin, treatment context and actual dose field |
| `0008_accounts_and_care.sql` | Auth sessions, care items, visit briefs and refresh-token session link |
| `0009_nasty_robbie_robertson.sql` | Clinician AI conversations and messages |
| `0010_patient_ai.sql` | Patient AI conversations and messages |
| `0011_media_assets.sql` | Media asset ownership/status and profile-photo asset references |

Full table definitions are best read from the Drizzle schema and migration SQL, not inferred from this summary. There is no row-level security in the current schema; application queries enforce ownership and active-relationship access.