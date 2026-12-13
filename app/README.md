# Audire Flutter App

This directory contains the Flutter application. Start here for package-specific setup; use the
[repository README](../README.md) for product capabilities and platform status.

## Development

From `app/`:

```sh
flutter pub get
flutter run
```

## Validation

```sh
dart format lib test
flutter analyze
flutter test
```

The current widget test is a placeholder and does not pump the Audire UI. Add focused widget or
service tests when changing behavior.

## Application entry points

- `lib/main.dart` initializes preferences and the application theme.
- `lib/screens/` contains user-facing workflows.
- `lib/services/` contains extraction, OCR, audio, storage, translation, dictionary, and update logic.
- `assets/` contains bundled language resources and branding.
- `test/` contains the Flutter test suite.

## Platform notes

Android is the primary verified target. iOS has a runner project, while web, Linux, macOS, and
Windows directories are scaffolds and should not be treated as supported until separately tested.

For detailed setup and change expectations, see:

- [Contributing guide](../CONTRIBUTING.md)
- [System architecture](../docs/architecture.md)
