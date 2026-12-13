# System Architecture

This document describes the current implementation of Audire. It is an engineering reference,
not a compatibility guarantee for every Flutter platform directory in the repository.

## Architectural overview

```mermaid
flowchart TD
    User[User] --> Home[Home and Library Screens]
    Home --> Picker[File Picker / Camera]
    Home --> Scanner[Device File Scanner]

    Picker --> Reader[Reader Screen]
    Scanner --> Reader

    Reader --> Extractors[PDF, DOCX, TXT, and OCR]
    Extractors --> Reader

    Reader --> TTS[Device Text-to-Speech]
    Reader --> Translation[Translation Service]
    Reader --> Dictionary[Dictionary Service]

    Reader --> Local[(SharedPreferences)]
    Dictionary --> Assets[(Bundled Assets)]
    Translation --> Assets
    Translation --> Cache[(App Cache)]

    Translation --> Network[Optional Translation Service]
    Updates[Update Service] --> GitHub[GitHub Releases API]
    Settings[Settings Screen] --> Updates
```

Audire uses a screen-and-service structure. Screens coordinate user workflows and UI state;
services isolate persistence, extraction, OCR, audio, dictionary lookup, translation, and updates.

## Application entry point

`app/lib/main.dart` is the process entry point:

1. Ensure Flutter bindings are initialized.
2. Load `theme_mode` from `SharedPreferences`.
3. Initialize `AudireApp` with the saved theme mode.
4. Display `HomeScreen` as the application route.

Theme changes use `AudireApp.themeNotifier`, allowing settings to update `MaterialApp` at runtime.

## Component responsibilities

| Area | Responsibility |
| --- | --- |
| `main.dart` | App startup, saved theme initialization, and root `MaterialApp` configuration |
| `lib/screens/home_screen.dart` | Primary entry, file and camera actions, navigation, and home widgets |
| `lib/screens/library_screen.dart` | Device-file discovery and library presentation |
| `lib/screens/reader_screen.dart` | Text extraction, pagination, playback controls, translation, and word lookup |
| `lib/screens/dictionary_screen.dart` | Dictionary search and definition display |
| `lib/screens/bookmarks_screen.dart` | Saved bookmark browsing |
| `lib/screens/history_screen.dart` | Reading-history browsing |
| `lib/screens/stats_screen.dart` | Local usage statistics |
| `lib/screens/settings_screen.dart` | Voice, theme, language, timer, and update preferences |
| `lib/services/` | Reusable platform and local-data operations |
| `assets/` | Compressed dictionary and JSON resources |

## Reading flow

```mermaid
sequenceDiagram
    actor User
    participant UI as App Screen
    participant Source as File / Camera
    participant Extract as Extraction / OCR
    participant Reader as Reader Screen
    participant TTS as Device TTS

    User->>UI: Choose a document or capture an image
    UI->>Source: Open file picker or image picker
    Source-->>UI: Selected file
    UI->>Extract: Extract text from the file
    Extract-->>Reader: Normalized text
    Reader->>Reader: Divide text into reading pages
    Reader-->>User: Display text and controls
    User->>Reader: Start playback
    Reader->>TTS: Send text, voice, speed, and pitch
    TTS-->>User: Spoken output
```

The supported source types are PDF, DOCX, TXT, JPG, JPEG, and PNG. The file picker and device
scanner do not both provide identical behavior: the scanner is implemented for Android storage
locations and is not a cross-platform file index.

### Text extraction

- PDF text is obtained through `read_pdf_text`.
- DOCX text is converted through `docx_to_text`.
- TXT text is read directly.
- JPG, JPEG, and PNG text is recognized with Google ML Kit text recognition.

Extraction results are normalized and split into pages for the reader UI. OCR quality depends on
image resolution, lighting, language, and document layout.

## Audio and playback

`flutter_tts` sends text and playback settings to the device speech engine. Available languages and
voices vary by platform and installed system components.

The app also initializes `audio_service` and `audio_session` through `TtsAudioHandler` to integrate
playback with system media controls and audio-session behavior. Audio playback is not tied to a
central server.

## Persistence model

`SharedPreferences` is the primary local persistence mechanism.

| Data | Storage owner |
| --- | --- |
| Theme mode and reader preferences | `SharedPreferences` |
| Reading history and bookmarks | History and bookmark services |
| Reading and dictionary statistics | Statistics service |
| Daily-word state | Daily-word service |
| Translation result cache | SHA-256-named text files in the application cache directory |

Translation cache names are derived from the source text and language code. Cached files avoid
repeated translation work but are not an encrypted data store.

## Bundled resources

| Asset | Purpose |
| --- | --- |
| `dictionary.json.gz` | Compressed offline dictionary loaded by `DictionaryService` |
| `phrasebook.json` | Bemba and Nyanja phrase mappings and fallback translations |
| `words_daily.json` | Daily-word content |
| `icon.png` | Launcher and splash artwork |
| `branding.png` | Splash branding artwork |

Assets are declared in `app/pubspec.yaml` and are packaged with the application.

## Translation architecture

`TranslationService` chooses a translation path from the target language:

- French and Spanish use Google ML Kit on-device translation models.
- Bemba and Nyanja first attempt the free online translator package.
- If an online request fails, Bemba and Nyanja fall back to phrase matching in the bundled
  phrasebook.
- English is returned unchanged.

ML Kit language models are downloaded with the model manager when they are not already installed.
On-device translation results are cached with the same service as online results.

### Network and privacy boundaries

The core reading path can operate offline once required app assets and, for ML Kit translation,
language models are available.

- Bemba and Nyanja online requests send source text to the configured translator service.
- The update service sends a request to `api.github.com/repos/Maliseni1/Audire/releases/latest`.
- No account, app backend, analytics service, or central reading database is defined in the
  current architecture.

This implementation description is not a substitute for a full privacy policy or legal data review.

## Platform boundaries

### Android

Android is the primary implemented target. The app requests storage and camera permissions and
scans a fixed set of Android folders:

- `/storage/emulated/0/Download`
- `/storage/emulated/0/Documents`
- `/storage/emulated/0/Books`
- `/storage/emulated/0/DCIM/Camera`
- `/storage/emulated/0/Pictures`

Android 11 and newer use manage-external-storage permissions when available; older releases use
storage permission. Platform behavior may differ with Android scoped storage and device vendors.

### iOS

The iOS runner project exists. The repository does not yet establish complete support for every
Flutter plugin or user workflow on iOS. Verify permissions and platform-specific plugin behavior
before claiming iOS parity.

### Other platforms

The web, Linux, macOS, and Windows directories are Flutter project scaffolds. File scanning,
permissions, OCR, TTS, and media-control support should be verified before those targets are
advertised as supported.

## Security and release considerations

- Do not commit `android/key.properties`, keystores, credentials, or generated build output.
- Android release signing values are local configuration referenced by Gradle.
- Cached translations contain source or translated text and should be considered app-private data,
  not permanent account data.
- Permission failures and network failures should degrade to a usable fallback where implemented.

## Documentation map

- [Project README](../README.md)
- [Contributing guide](../CONTRIBUTING.md)
- [Flutter app README](../app/README.md)