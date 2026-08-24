<div align="center">

# 🌾 KrishiBondhu

### Weather-Based Crop Advisory & Smart Market Price Comparison — for Farmers

![Flutter](https://img.shields.io/badge/Flutter-Framework-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-Language-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?logo=firebase&logoColor=black)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-3DDC84)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

**KrishiBondhu** is a cross-platform **Flutter** application that helps small and marginal
farmers make better daily decisions by combining **weather forecasts** and **nearby market
price information** into one simple, localized, bilingual (English / বাংলা) tool.

---

## ✨ Features

- 👤 **Authentication & profile** — register with phone/email, pick a role (Farmer / Trader /
  General user), location and the crops you grow.
- ⛅ **Weather forecast** — live 5-day forecast from the Open-Meteo API (free, no key required).
- 🌱 **Crop-specific advisory** — rule-based mapping of weather into plain-language, crop-aware
  farming actions.
- ⚠️ **Severe-weather emergency alerts** — storm and heavy-rain warnings.
- 🛒 **Nearby market locator** — markets within a chosen radius, each with its distance.
- 🏷️ **Crowd-sourced price reporting** — anyone can submit today's price for a crop at a market;
  every entry is tagged with the contributor and time.
- 📊 **Smart price comparison** — average / best price, sort by distance or price.
- 🎯 **Target price & price alerts** — get notified when a nearby market reaches your target.
- ⏰ **Smart task reminders** — irrigation / spraying reminders that **auto-reschedule** when the
  weather turns bad on their scheduled day.
- 🔄 **Live cross-device sync** — with Firebase enabled, data submitted on one device appears on
  every other device in real time.
- 🌐 **Bilingual, icon-based interface** — English and Bangla, switchable any time.

---

## 🧱 Technology

| Layer | Technology |
|-------|------------|
| Frontend | Flutter (Dart), Material 3 |
| Live database / sync | Cloud Firestore (Firebase) |
| Local storage | `shared_preferences` |
| Weather API | Open-Meteo (no API key required) |
| Hosting | Firebase Hosting / Netlify (static web build) |

---

## 📲 Demo accounts

Three accounts in **Chattogram** are pre-loaded so every role can be demonstrated. On the login
screen tap **Farmer**, **Trader** or **General user**, or type the ID / password:

| Role | Login ID | Password |
|------|----------|----------|
| Farmer | `rosni` | `1234` |
| Trader | `mehedi` | `1234` |
| General user | `nafisa` | `1234` |

---

## 🚀 Getting started

```bash
flutter pub get
flutter run -d chrome        # or any connected device / emulator
```

### Build

```bash
flutter build apk --release   # Android  → build/app/outputs/flutter-apk/app-release.apk
flutter build web --release   # Web      → build/web/
```

> No Android Studio? Every push triggers **GitHub Actions** to build the APK automatically —
> download it from the **Actions** tab → *Artifacts*.

See **[SETUP.md](SETUP.md)** for enabling live cross-device sync (Firebase), and for Android /
iOS / web deployment steps.

---

## 📁 Project structure

```
lib/
├── main.dart          App entry, theme, splash & intro
├── state.dart         App state, persistence, live sync, weather, seeding
├── data.dart          Models, static data, weather engine, advisory rules
├── strings.dart       English + Bangla translations
├── theme.dart         Design tokens & Material theme
├── ui.dart            Shared widgets
├── screen_auth.dart   Login & registration flow
└── screen_main.dart   Home, Weather, Market, Tasks, Profile + sheets
```

---

## 👥 Team

| Name | Responsibility |
|------|----------------|
| Nafisa Jahan | App UI/UX design and frontend development |
| Rosni Akter | System architecture, backend development and API integration |
| Md. Mehedi Hasan | Database design |

---

## 📄 License

Released under the **MIT License** — see [LICENSE](LICENSE).
