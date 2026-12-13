<p align="center">
  <img src="app/assets/icon.png" alt="Audire app icon" width="112">
</p>

<h1 align="center">Audire</h1>

<p align="center">
  <strong>Turn documents and photos into a listenable reading experience.</strong>
</p>

<p align="center">
  <a href="https://github.com/Maliseni1/Audire/releases"><img alt="GitHub Release" src="https://img.shields.io/github/v/release/Maliseni1/Audire?display_name=tag&style=for-the-badge"></a>
  <a href="https://github.com/Maliseni1/Audire/actions"><img alt="Build Status" src="https://img.shields.io/badge/build-Flutter-673AB7?style=for-the-badge&logo=flutter&logoColor=white"></a>
  <a href="https://github.com/Maliseni1/Audire/issues"><img alt="Issues" src="https://img.shields.io/github/issues/Maliseni1/Audire?style=for-the-badge"></a>
</p>

<p align="center">
  Audire is a Flutter app for reading local files aloud, recognizing text from images,
  saving reading progress, and continuing reading where you left off.
</p>

## Overview

Audire combines document extraction, image OCR, text-to-speech, local reading data, translation,
and language-learning resources in one mobile experience.

| Capability | Details |
| --- | --- |
| Document reading | Open PDF, DOCX, and TXT files |
| Camera and image OCR | Capture or select JPG, JPEG, and PNG images |
| Text-to-speech | Select a device voice, adjust speed and pitch, and use playback controls |
| Reading continuity | Continue from history, add bookmarks, and track reading activity |
| Language tools | Look up words and translate supported target languages |
| Learning resources | Browse the bundled phrasebook and daily words |
| Appearance | Choose system, light, or dark mode |

## Privacy and connectivity

Audire is designed around local data. Files, extracted text, OCR, installed text-to-speech voices,
dictionary lookup, preferences, bookmarks, history, and statistics remain on the device unless a
feature explicitly uses a network service.

| Feature | Connection and data behavior |
| --- | --- |
| PDF, DOCX, TXT, and image reading | Local processing |
| Dictionary and phrasebook | Bundled app assets |
| Speech playback | Uses voices supplied by the device TTS engine |
| French and Spanish translation | ML Kit on-device models; the required model may be downloaded after first use |
| Bemba and Nyanja translation | Tries an online translator, then falls back to the bundled phrasebook |
| Update check | Queries the GitHub releases API |

> Text submitted for Bemba or Nyanja online translation may leave the device. The app does not
> require an account and does not maintain a central reading database.

## Platform support

| Target | Status |
| --- | --- |
| Android | Primary supported target; file scanning, permissions, media playback, and release configuration are implemented |
| iOS | Runner project exists; feature coverage has not been fully verified |
| Web, Linux, macOS, Windows | Flutter scaffold directories exist; they are not established supported targets |

## Getting started

### Prerequisites

- Flutter SDK compatible with Dart `^3.9.2`
- Android SDK and Android Studio, or another configured Android toolchain
- Xcode and macOS for iOS builds

Verify the toolchain:

```sh
flutter --version
flutter doctor
```

### Run from source

```sh
git clone https://github.com/Maliseni1/Audire.git
cd Audire/app
flutter pub get
flutter run
```

### Useful commands

Run these from `app/`:

```sh
flutter analyze
flutter test
flutter build apk
```

For an iOS build:

```sh
flutter build ios
```

## Repository layout

```text
Audire/
├── app/                    Flutter application
│   ├── assets/             Dictionary, phrasebook, daily words, icon, and branding
│   ├── lib/
│   │   ├── screens/        User-facing workflows
│   │   └── services/       Reading, storage, audio, OCR, and translation support
│   ├── android/            Android runner and release configuration
│   ├── ios/                iOS runner project
│   └── test/               Flutter tests
├── docs/                   System and implementation documentation
├── CONTRIBUTING.md         Development and contribution expectations
└── README.md               Project overview
```

## Documentation

- [System architecture](docs/architecture.md) — components, reading flow, storage, network boundaries, and platform details
- [Contributing](CONTRIBUTING.md) — setup, validation, pull requests, and signing guidelines
- [Flutter app notes](app/README.md) — application-directory quick start

## Project status

Audire is under active development. Android is the primary target, and desktop and web platform
folders should be treated as scaffolds until their workflows are verified.

The existing widget test is still a counter-template placeholder and does not exercise Audire.
See [CONTRIBUTING.md](CONTRIBUTING.md) before relying on `flutter test` as product-level validation.

## Contributing

Contributions are welcome. Please keep changes focused, document behavior changes, and include
manual verification steps for platform permissions, OCR, file access, or speech playback.

For development instructions, see [CONTRIBUTING.md](CONTRIBUTING.md).
