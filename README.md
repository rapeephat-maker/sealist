# SeaList 🌊

"เคลียร์หัว แล้วไปใช้ชีวิตต่อ" — Clear your mind, then go live your life.

A calm, offline-first Todo + Notes + Reminders app. No Firebase, no login,
no accounts — everything lives on the device.

## Getting started

```bash
flutter pub get
flutter run
```

That's it — no backend, no API keys, no `.env` file. Data currently lives in
memory (see "Persistence" below) and is seeded with a few sample tasks/notes
so the app looks alive on first run.

## Project structure

```
lib/
  main.dart                      entry point (sets up Thai date symbols + notifications)
  app/
    app.dart                     MaterialApp + MultiProvider wiring + Thai localization
    theme.dart                   ThemeData: rounded cards, soft shadows, Mali/Sarabun fonts
    text_styles.dart             AppText.heading (the cute Mali heading style)
    colors.dart                  the ocean + pastel color palette, all in one place
  models/
    task_item.dart                Task model + Priority / ReminderType enums
    note_item.dart                Note model
  providers/
    task_provider.dart            in-memory task state (add/update/delete/toggle)
    note_provider.dart            in-memory note state (add/update/delete/pin/search)
    settings_provider.dart        notification toggle, default reminder time
  services/
    notification_service.dart     flutter_local_notifications wrapper
  widgets/
    main_shell.dart               bottom nav shell (Today / Notes / Settings)
    wave_header.dart               layered waves + bubbles behind the Today greeting
    empty_state.dart               reusable calm empty-state widget (with the mascot)
    sea_mascot.dart                "Sea" the seal, drawn with CustomPaint (no assets)
    soft_card.dart                 the shared rounded/soft-shadow card
    gradient_fab.dart              ocean-gradient "+" button
  screens/
    today/
      today_screen.dart
      widgets/
        task_tile.dart
        progress_ring.dart
        quick_add_sheet.dart      the "+" bottom sheet (Task / Note / Reminder)
    task/
      task_detail_screen.dart
      edit_task_screen.dart
    notes/
      notes_screen.dart
      note_detail_screen.dart
      edit_note_screen.dart       used for both "create" and "edit"
      widgets/
        note_card.dart
    settings/
      settings_screen.dart
    onboarding/
      notification_permission_screen.dart
```

Everything is grouped by feature (`today/`, `task/`, `notes/`, `settings/`,
`onboarding/`), with cross-cutting stuff (`theme`, `models`, `providers`,
`services`, shared `widgets`) pulled out to their own top-level folders —
so if V2 adds a feature, it gets its own folder and doesn't tangle with the
others.
