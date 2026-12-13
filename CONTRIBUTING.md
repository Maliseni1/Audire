# Contributing

Thanks for helping improve Audire. Keep changes focused, preserve the existing Flutter structure, and describe the behavior affected by a change.

## Development setup

Install Flutter with a Dart SDK compatible with the constraint in `app/pubspec.yaml`, then configure the platform toolchain you intend to use. From the repository root:

```sh
cd app
flutter pub get
flutter run
```

Android is the main development target. Building for iOS requires macOS and Xcode. Other platform directories are scaffolds and are not currently verified as supported.

## Before opening a change

Run the checks relevant to your change from `app/`:

```sh
dart format lib test
flutter analyze
flutter test
```

The current `test/widget_test.dart` is a counter-template test and does not pump Audire. Treat it as placeholder coverage, not evidence that app workflows pass. Add or update focused tests when changing behavior, and include the manual device checks needed for platform-specific flows such as file access, OCR, and speech playback.

## Changes and pull requests

- Keep pull requests focused and explain the user-visible or internal behavior change.
- Include steps to reproduce or verify the change; attach screenshots for meaningful UI changes.
- Call out platform, permission, and network requirements.
- Update the README or system documentation when behavior, setup, or data handling changes.
- Do not commit generated build output, signing credentials, keystores, or local `android/key.properties` files.

## Android release signing

The Android release configuration reads signing values from `app/android/key.properties`. Keep that file and the referenced keystore local. Do not paste credentials into issues or pull requests.