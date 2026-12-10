# Patient Android app

Native Android app, application ID `me.glycotwin.patient`, minimum SDK 26, compile/target SDK 37. UI is Kotlin + Jetpack Compose and Material 3. Release builds require HTTPS; debug allows cleartext and accepts the `API_BASE_URL` Gradle property. The authoritative build file is [`app/build.gradle.kts`](../../apps/patient_mobile/app/build.gradle.kts).

## Source layout

Under `apps/patient_mobile/app/src/main/java/me/glycotwin/patient/`:

- `ui/screens/` and `ui/components/`: Today/dashboard, profile, care, records, glucose trends, lifestyle, medications, visit preparation and data connections.
- `ui/viewmodel/PatientViewModel.kt`: screen state and patient workflow coordination.
- `data/remote/`: Retrofit endpoints and DTOs; [`GlycoTwinApi.kt`](../../apps/patient_mobile/app/src/main/java/me/glycotwin/patient/data/remote/GlycoTwinApi.kt).
- `data/repository/`: authenticated request and result handling; [`PatientRepository.kt`](../../apps/patient_mobile/app/src/main/java/me/glycotwin/patient/data/repository/PatientRepository.kt) and `AuthRepository.kt`.
- `data/local/TokenStorage.kt`: encrypted session token storage backed by Android Keystore.
- `data/health/HealthConnectGlucose.kt`: permission-gated Health Connect read; [`HealthPermissionsActivity.kt`](../../apps/patient_mobile/app/src/main/java/me/glycotwin/patient/HealthPermissionsActivity.kt) manages permission UX.
- `data/wear/WearBridge.kt`: opt-in watch pairing, latest glucose sharing, queued activity uploads and acknowledgment reconciliation.

## Health Connect

`HealthConnectGlucose.availableSources()` reads `BloodGlucoseRecord` data from the preceding seven days, follows page tokens, retains each record's origin package and Health Connect record ID, and expresses glucose in mg/dL. It requires the user-granted Health Connect read permission. The app sends imports to `POST /api/v1/patient/glucose-readings/import`; stable identity supports idempotent retry. This is import of records made available by Health Connect, not direct CGM-device integration by GlycoTwin.

## Security and boundaries

Session values are stored with Android Keystore-backed encryption. The server remains the authorization authority. The app exposes separate patient controls for sharing the latest glucose value and syncing activity; turning one on does not enable the other. The watch only shares records through the paired phone and an activity pairing session.

The debug replay is synthetic and available only for debug builds with an `@example.test` account, and the API additionally requires local development/demo-mode restrictions. Production APKs are beta tester builds; use synthetic data only.

## Dependencies and commands

Version catalog [`gradle/libs.versions.toml`](../../apps/patient_mobile/gradle/libs.versions.toml): Android Gradle Plugin `9.5.1`, Kotlin `2.2.10`, Compose BOM `2025.05.00`, Retrofit `2.11.0`, Gson `2.11.0`, Coroutines `1.10.2`, Lifecycle `2.9.0`. App build additionally declares Health Connect client `1.1.0` and Play Services Wearable `19.0.0`.

```bash
cd apps/patient_mobile
./gradlew :app:testDebugUnitTest :app:assembleDebug
./gradlew :app:assembleDebug -PAPI_BASE_URL=http://10.0.2.2:5050/api/v1/
```

Use `10.0.2.2` from the Android Emulator to reach a host machine. See [developer guides](../guides/README.md) and [release workflows](../infrastructure/README.md).