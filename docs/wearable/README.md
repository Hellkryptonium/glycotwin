# Wear OS companion

The companion is a separate Android application in `apps/wearable`, namespace/application ID `me.glycotwin.patient` so it can pair with the phone install. It is not a standalone API client. Google Play Services Wearable Data Layer transports records to the paired phone; the phone performs authenticated API uploads.

## Source and data flow

- [`MainActivity.kt`](../../apps/wearable/app/src/main/java/me/glycotwin/patient/MainActivity.kt) renders shared glucose, phone connectivity, workout and replay UI.
- [`WatchDataLayer.kt`](../../apps/wearable/app/src/main/java/me/glycotwin/patient/WatchDataLayer.kt) observes phone capability and Data Layer items, validates snapshots, retains unacknowledged samples and handles pairing changes.
- [`WorkoutRecorder.kt`](../../apps/wearable/app/src/main/java/me/glycotwin/patient/WorkoutRecorder.kt) samples available step and heart-rate sensors only during a user-started workout. Permissions and sensor availability are optional; workouts can complete without those measurements.
- Activity resources and manifest are under `app/src/main`; [`AndroidManifest.xml`](../../apps/wearable/app/src/main/AndroidManifest.xml) declares the watch feature and optional step sensor.

The phone publishes `/glycotwin/glucose/v1` (latest reading when the patient enables sharing) and `/glycotwin/pairing/v1` (activity-sharing session state). The watch publishes `/glycotwin/activity/v1/{eventId}` records for `steps`, `heart_rate` or `workout`. The phone posts these in batches to `/api/v1/patient/device-activity` and writes `/glycotwin/activity-ack/v1/{eventId}` only after a successful API response. Data is retried while phone app reconciliation is running; it is not a background-independent guarantee when the app is stopped.

The patient controls latest-glucose sharing and activity synchronization separately. Activity has a UUID session identifier; changing/disabling the session causes stale queued records to be discarded rather than assigned to a new pairing. Replay activity is marked simulated and API-gated.

## Dependencies and commands

Version catalog [`gradle/libs.versions.toml`](../../apps/wearable/gradle/libs.versions.toml): Android Gradle Plugin `9.5.1`, Play Services Wearable `19.0.0`, AndroidX Core `1.19.1`, AppCompat `1.8.0`, Material `1.14.0`, JUnit `4.13.2`.

```bash
cd apps/wearable
./gradlew :app:testDebugUnitTest :app:assembleDebug
```

Pairing/release verification requires compatible phone and watch installs using the same application ID and release certificate. The manually dispatched watch beta workflow signs and publishes its own APK. See [assets](../assets/README.md) for the non-product screenshot placeholder and [infrastructure](../infrastructure/README.md) for release details.