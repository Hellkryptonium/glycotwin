# Developer guides

## Local API and dashboard

1. Install Node.js/npm and run PostgreSQL. Create local API settings from [`apps/api/.env.example`](../../apps/api/.env.example); use fresh local JWT secrets and a local-only database URL.
2. From `apps/api`, run `npm ci`, `npm run db:migrate`, and `npm run dev`. The default API port is `5050`.
3. In `apps/doctor_dashboard`, run `npm ci`, copy `.env.example` to `.env.local`, and run `npm run dev`. Its default proxy points to `http://127.0.0.1:5050/api/v1`; set `FRONTEND_ORIGIN` to the exact browser origin, normally `http://localhost:3000`.
4. Doctor account approval/verification is server policy; setting demo auto-approval is not appropriate for production. A submitted registration number alone is not doctor verification.

For containerized local PostgreSQL and the opt-in device integration setup, see [`development-guide.md`](../development/development-guide.md) and [`apps/api/README.md`](../../apps/api/README.md).

## Android

Open `apps/patient_mobile` in Android Studio or run `./gradlew :app:assembleDebug`. For Android Emulator access to host port 5050, use `-PAPI_BASE_URL=http://10.0.2.2:5050/api/v1/`. Start with synthetic accounts/data. Release builds force HTTPS.

Grant Health Connect blood-glucose read permission in the app before source discovery/import. It reads the previous seven days and groups rows by source app. Phone-to-watch pairing requires both installs to use the same application ID/signing key; opt into glucose and activity sharing independently.

## Wear OS

Run the wearable Gradle project separately or use the signed watch beta. Pair compatible installs, open the companion on watch and phone, then grant requested activity/heart-rate permissions when using a timed workout. Sensor availability varies; workout recording remains available with no sensors. Watch activity reaches the API only through the phone.

## ML research

The Pima API requires locally generated data/model artifacts:

```bash
cd apps/ml-service
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/download_data.py
python scripts/train.py
python -m uvicorn app.main:app --reload
```

NHANES downloads and generated participant-level outputs remain local and ignored. Follow the [experiment README](../../apps/ml-service/experiments/nhanes/README.md); do not copy participant-level files into docs or Git.

## Database changes

Update Drizzle schema definitions, generate a migration with `npm run db:generate`, inspect the SQL, test against a disposable PostgreSQL database, and apply with `npm run db:migrate`. Keep migrations forward-only and review/back up before any production change. See [schema and migration index](../database/README.md).