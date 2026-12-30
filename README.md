<p align="center">
  <img src=".github/art/icon.png" width="96" height="96" alt="Verso icon" />
</p>

<h1 align="center">Verso</h1>

<p align="center">
  Local-first OPDS e-book reader for iOS and Android.<br />
  Connect Calibre-Web, Kavita, or Komga, cache your catalog in SQLite, sync reading position with KOReader, and read EPUBs offline.
</p>

<p align="center">
  <a href="https://github.com/AlejandroAkbal/Verso/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-AGPL--3.0-111827?style=flat-square" alt="License: AGPL-3.0-or-later" />
  </a>
  <a href="https://docs.expo.dev/versions/v57.0.0/">
    <img src="https://img.shields.io/badge/Expo-SDK%2057-4630EB?style=flat-square" alt="Expo SDK 57" />
  </a>
  <a href="https://reactnative.dev/">
    <img src="https://img.shields.io/badge/React%20Native-0.86-0EA5E9?style=flat-square" alt="React Native 0.86" />
  </a>
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square" alt="TypeScript Strict" />
  </a>
  <a href="https://github.com/readium/mobile">
    <img src="https://img.shields.io/badge/Reader-Readium%20EPUB-C2410C?style=flat-square" alt="Readium EPUB Engine" />
  </a>
</p>

<p align="center">
  <img src=".github/art/preview.png" width="800" alt="Verso iOS and Android screens showing pitch-black OLED OPDS catalog grid, dark Readium EPUB reader with KOReader Sync, and light/sepia reader themes" />
</p>

## Offline-first OPDS reading

Verso treats your self-hosted library as primary storage on your device. Every OPDS catalog snapshot is written to local SQLite (`expo-sqlite`), downloads run in background URL sessions (`expo-file-system`) with periodic queue retries (`expo-background-task`), and network drops fall back to the cached catalog instead of an empty screen.

- **OPDS Atom/XML client:** Parses OPDS feeds with `fast-xml-parser` (30 s feed timeout, 120 s paginated fetch timeout), normalizes server URLs (auto-appending `/opds` when omitted), prefers standard EPUB acquisition links over KEPUB, and stores HTTP Basic Auth passwords in `expo-secure-store`.
- **Readium EPUB reader:** Powered by `react-native-readium` (`5.0.0-rc.17`) with native Table of Contents, persisted Readium locators, ambient cover tinting, 3 reader themes (`dark`, `sepia`, `light`), 3 font families (`serif`, `sans-serif`, `monospace`), font size (`1.0` to `3.0`), line height (`1.0` to `2.0`), page margins (`0.5` to `4.0`), text alignment (`justify`, `start`), and a publisher-styles toggle.
- **KOReader Sync (KOSync):** Bidirectional reading-progress sync via `partial_md5` (default) or `filename` document IDs, supporting both legacy KOReader sync servers (`https://sync.koreader.rocks` via `X-Auth-User`/`X-Auth-Key`) and Calibre-Web Automated (`/kosync` via HTTP Basic Auth), plus conflict prompts so an open reading session never jumps unexpectedly.
- **Pitch-black OLED chrome:** App UI uses a `#000000` design system (`@shopify/restyle`), 3-column square-jacket cover grid (`@shopify/flash-list`), inline progress footer bands, and dominant-color detail views (`react-native-image-colors` + `expo-blur`).
- **Five UI languages:** Ships with English (`en`), Spanish (`es`), Arabic (`ar`), Hindi (`hi`), and Chinese (`zh`) locales via `i18next` and `expo-localization`.

## Supported OPDS servers

Verso connects to any standard OPDS 1.x Atom/XML catalog and bundles two public [Project Gutenberg](https://www.gutenberg.org/) feeds out of the box so you can test the app before adding a private server.

| Server | OPDS catalog | Auth | KOReader Sync | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Calibre-Web Automated (CWA)** | Supported (`/opds`) | HTTP Basic Auth | Built-in (`/kosync` + range partial-MD5) | URL normalizer derives `/opds` and `/kosync` automatically |
| **Calibre-Web** | Supported (`/opds`) | HTTP Basic Auth | Via external KOSync server | Auto-appends `/opds` when given bare server origin |
| **Kavita** | Supported | OPDS URL / Basic Auth | Via external KOSync server | Standard Atom/XML acquisition and navigation feeds |
| **Komga** | Supported | HTTP Basic Auth | Via external KOSync server | Standard Atom/XML OPDS feeds (EPUB books) |
| **Project Gutenberg / public feeds** | Bundled defaults | None | Via external KOSync server | Pre-seeded for demo and library-switching |

## Comparison with mobile OPDS readers

| App | License | Platforms | Offline SQLite catalog | EPUB engine | KOReader Sync |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Verso** | AGPL-3.0-or-later | iOS and Android | Yes | Readium (`react-native-readium`) | Built in (`sync.koreader.rocks` + CWA `/kosync`) |
| **KOReader** | AGPL-3.0 | Android, e-ink, Linux (no iOS) | Local filesystem | Crengine / MuPDF | Native |
| **Panels / KyBook** | Proprietary | iOS only | App-managed | Custom / WebView | Paid / limited |
| **Moon+ Reader** | Proprietary (freemium) | Android only | App-managed | Custom | Limited / third-party |
| **Readest** | AGPL-3.0 | Desktop, iOS, Android, Web | Cloud/local | Foliate.js | Built in |

## Quick start (development build)

Verso requires a native development build because it links `react-native-readium`, `expo-sqlite`, `expo-background-task`, and Nitro Modules. Expo Go is not supported.

### Prerequisites

- Node.js 22+ and `pnpm` (`packageManager: pnpm@11.10.0`)
- Xcode (iOS deployment target `16.4`) or Android SDK (`compileSdkVersion 35`, `targetSdkVersion 35`)

### Run on iOS Simulator or Android Emulator

```bash
git clone https://github.com/AlejandroAkbal/Verso.git
cd Verso
pnpm install
pnpm run:ios       # builds native iOS dev client and launches simulator
# or
pnpm run:android   # builds native Android dev client and launches emulator
```

If the native dev client is already installed, start Metro only:

```bash
pnpm start
```

For physical devices, build a development client with EAS:

```bash
eas build --profile development --platform ios
pnpm start
```

If CocoaPods fails on `cdn.cocoapods.org` SSL errors, run `pnpm pod-install`.

### Optional local dev secrets

For local server prefills during development, copy `src/config/dev-secrets.example.ts` to `src/config/dev-secrets.ts` (gitignored).

## Architecture

```mermaid
flowchart LR
  OPDS["OPDS Atom/XML Server"] --> Parser["fast-xml-parser"]
  Parser --> RQ["TanStack Query"]
  RQ --> DB[("SQLite (expo-sqlite)")]
  DB --> Grid["Library Grid (FlashList)"]
  Grid --> Detail["Book Detail"]
  Grid --> Queue["Background Download Queue"]
  Queue --> FS[("Local EPUB Files")]
  FS --> Readium["Readium EPUB Reader"]
  Readium <--> KOSync["KOReader Sync (KOSync / CWA)"]
```

- `src/app/`: Expo Router screens (`(onboarding)`, `(tabs)` library, `book/[id]`, `reader/[id]`, `reader/toc`, `reader/settings`, `settings/*`)
- `src/services/opds/`: OPDS XML parser, URL normalization, connection tester, credential lookup
- `src/services/downloads/`: Background download queue and periodic retry worker
- `src/services/koreader/`: KOSync HTTP client, CWA `/kosync` range partial-MD5 progress restore, document ID calculators, conflict orchestration
- `src/services/reader/`: Persisted Readium reader preferences
- `src/db/`: SQLite schema, versioned migrations, typed queries, and hooks
- `src/i18n/locales/`: `en`, `es`, `ar`, `hi`, and `zh` translations

## Development and testing

| Command | Purpose |
| :--- | :--- |
| `pnpm test` | Run Vitest unit tests (8 suites covering OPDS parser/URLs and KOReader sync) |
| `pnpm typecheck` | Run strict TypeScript check (`tsc --noEmit`) |
| `pnpm lint` | Run Expo ESLint checks |
| `pnpm verify:preflight` | Run `pnpm typecheck && pnpm lint` |
| `pnpm e2e:ios` | Run Maestro end-to-end flows in `.maestro/*.yaml` |

## Known limits

- **Early development:** App screens, SQLite schema migrations, and APIs are actively evolving.
- **EPUB only:** PDF, CBZ/CBR comics, and plain-text readers are out of scope; Verso renders EPUB files through Readium.
- **KOReader Sync scope:** Syncs reading progress percentage and timestamps only; highlights, notes, and bookmarks are not part of the KOReader progress sync protocol.
- **App UI chrome is dark-only:** The library and settings interface uses pure `#000000` dark mode (`userInterfaceStyle: 'dark'`); light and sepia themes apply inside the EPUB reader canvas.
- **Expo Go unsupported:** Requires a native development build (`pnpm run:ios`, `pnpm run:android`, or `eas build`).

## License

[AGPL-3.0-or-later](LICENSE)
