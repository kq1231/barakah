# Barakah

A personal finance app for accounts, transactions, budgets and savings, built with Flutter.

**This is unfinished.** Accounts work, and transactions were in progress when I stopped in June 2025. The other screens are mostly design.

- `lib/design_system/` holds the building blocks, from small atoms up to full page templates.
- `lib/features/` has one folder per feature.
- `docs/` has the plans, including how transactions and entries fit together.

It uses Riverpod for state and [ObjectBox](https://objectbox.io/) for storage on the device.

```bash
flutter pub get
flutter run
```
