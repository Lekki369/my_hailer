# My Hailer

A Flutter logistics client for Android, iOS and web. This repository starts at the design stage. It contains platform runners, package dependencies and empty feature directories. The first approved UI milestone will add `lib/main.dart`.

The [backend repository](https://github.com/Lekki369/my_ehailer_backend) owns the Serverpod API, PostgreSQL data and shared client protocol. Firebase Auth supplies identity and FCM delivers notifications.

## Check the scaffold

Use Flutter 3.50.1 with Dart 3.14. From the repository root run `flutter pub get --enforce-lockfile` and `flutter analyze`. Building and running begins when the entry point exists. Firebase app registration and signing belong to each development or release environment.

| Path | Responsibility |
| --- | --- |
| `lib/core/` | Shared failures, route definitions, adaptive layout and style or asset registries. |
| `lib/features/` | Auth, delivery, map, wallet, dispatch, support, notifications and public tracking. Each has domain, infrastructure and presentation directories. |
| `assets/` | App-owned images and icons. |
| `test/`, `integration_test/` | Unit, widget and end-to-end checks as features land. |
| `docs/decisions/`, `docs/steps/` | Architecture decisions and verified implementation history. |

See the [feature layout decision](docs/decisions/001-feature-layout.md) for an example directory tree.

## First design milestone

Trace a customer requesting a bike quote. Decide what the screen collects, which role may enter it, how the app presents expired quotes, and where a wider viewport puts the map. Confirm the server contract before implementing the flow.

The organization prefix is `com.myhailer`. Flutter generated `com.myhailer.my_hailer` for Android and `com.myhailer.myHailer` for iOS.
