# KrishiBondhu (Flutter App)

Weather-Based Crop Advisory and Smart Market Price Comparison App for Farmers.

KrishiBondhu is a cross-platform Flutter application that helps small and marginal farmers
make better daily decisions by combining weather forecasts and nearby market price
information in one simple, bilingual (English and Bangla) tool.

## Features

- Registration and login with phone or email, role, location and crops.
- Live 5-day weather forecast from Open-Meteo (no API key required), plus a demo mode.
- Crop-specific weather advisory and severe-weather alerts.
- Nearby market locator with crowd-sourced price reporting.
- Price comparison, target price and price alerts.
- Task reminders that reschedule around bad weather.
- Optional live cross-device sync with Firebase.
- Bilingual English and Bangla interface.

## Technology

| Layer | Technology |
|---|---|
| Frontend | Flutter (Dart), Material 3 |
| Sync (optional) | Cloud Firestore |
| Local storage | shared_preferences |
| Weather API | Open-Meteo (no key required) |

## Demo accounts

| Role | Login ID | Password |
|------|----------|----------|
| Farmer | rosni | 1234 |
| Trader | mehedi | 1234 |
| General user | nafisa | 1234 |

## Getting started

```bash
flutter pub get
flutter run -d chrome
```

## Build

```bash
flutter build apk --release
flutter build web --release
```

Every push also builds the APK through GitHub Actions; download it from the Actions tab
under Artifacts. See SETUP.md for Firebase setup and deployment steps.

## Project structure

```
lib/main.dart          App entry, theme, splash
lib/state.dart         App state, persistence, sync, weather, seeding
lib/data.dart          Models, static data, weather engine, advisory rules
lib/strings.dart       English and Bangla text
lib/theme.dart         Colors and Material theme
lib/ui.dart            Shared widgets
lib/screen_auth.dart   Login and registration
lib/screen_main.dart   Home, Weather, Market, Tasks, Profile
```

## License

MIT — see LICENSE.
