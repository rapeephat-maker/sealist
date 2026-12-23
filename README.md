# SeaList 🌊

> เคลียร์หัว แล้วไปใช้ชีวิตต่อ — Clear your mind, then go live your life.

SeaList is a calm, offline-first Todo, Notes, and Reminders app built with Flutter. It helps you organize everyday tasks and thoughts in one simple place.

## Features

- **Tasks** — Create, edit, delete, prioritize, and complete tasks.
- **Reminders** — Schedule local reminders on your device.
- **Notes** — Create, edit, pin, search, and organize notes.
- **Daily progress** — See your task progress at a glance.
- **Thai language support** — Thai date labels and localized date/time pickers.
- **Offline-first** — No login, account, Firebase, or backend required.
- **Local data storage** — Tasks and notes remain saved on your device after restarting the app.

## Screenshots

<!-- Add app screenshots here -->

## Built with

- Flutter & Dart
- Provider (ChangeNotifier) for state management
- SharedPreferences for local task and note storage
- flutter_local_notifications for on-device reminders
- intl and flutter_localizations for Thai localization

## Getting started

Make sure Flutter is installed, then run:

```bash
flutter pub get
flutter run
```

No backend, API keys, or .env file are required.

## Project structure

```
lib/
  app/          App setup, theme, colors, and text styles
  models/       Task and note data models
  providers/    App state management
  services/     Local notification service
  widgets/      Shared UI components
  screens/
    today/      Daily task overview
    task/       Task details and editing
    notes/      Notes list and editor
    settings/   App settings
    onboarding/ Notification permission screen
```

## Notes

- Tasks and notes are stored locally on the device using SharedPreferences.
- Reminders are scheduled locally; no push notification server is used.
- Notification availability and behavior may vary by platform and device settings.
- The notification preference and default reminder time are not currently persisted after the app is closed.

## Design

SeaList's visual style is based on the original HTML/CSS prototype, with an ocean-inspired palette, soft rounded cards, layered wave elements, and **Sea**, the seal mascot.
