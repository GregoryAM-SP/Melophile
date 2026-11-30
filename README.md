# Melophile

Melophile is an unofficial, free music player for Android, built with Flutter.
Search and play music from the YouTube Music catalogue, read lyrics from
LRCLIB, and keep a library of liked songs, playlists, albums and artists — all
stored on your own device, with no account and no sign-in.

> Melophile is a personal, non-commercial hobby project. It is not affiliated
> with, endorsed by or sponsored by YouTube, Google, LRCLIB, Deezer, GitHub or
> any artist, label or rights holder.

## Features

- **Search and browse** songs, artists, albums, playlists and genres, with
  suggestions and recent searches.
- **Explore** new releases, the album charts and trending tracks and artists.
- **A library that stays local**: liked songs, playlists, saved albums,
  followed artists, listening history and layout preferences.
- **A full player** with a queue view, autoplay radio, a now-playing panel,
  track information and sharing.
- **Lyrics from LRCLIB**, matched to the length of the recording that is
  playing instead of whichever version LRCLIB returns first. Lyrics without
  timing are shown when no timed version matches.
- **Careful playback**: gapless playback, crossfade, resume where you left
  off, background playback with native media controls, and automatic radio
  continuation when the queue ends.
- **An adaptive interface**: sidebar-and-panels on wide windows, a compact tab
  layout on phones, and keyboard shortcuts for playback and navigation.
- **In-app updates** from this repository's GitHub Releases. A downloaded APK is
  checked to be a newer Melophile build for the same package before it is
  installed.
- **No tracking**: no accounts, no analytics, no advertising, and no Melophile
  server in the middle. The privacy policy and terms are in Settings → Legal.

## Install

1. Open [Releases](https://github.com/GregoryAM-SP/Melophile/releases) and
   download the latest `melophile-<version>.apk`.
2. Open the file. The first time, Android asks you to allow installs from your
   browser or file manager.
3. Update from **Settings → Updates**, or install a newer APK over the app.

Release APKs are signed with the release key, so Android refuses an install over
a build with a different signature; uninstall an older sideloaded copy first if
that happens.

An internet connection is needed: Melophile searches and streams from YouTube
Music and fetches lyrics from LRCLIB.

## How it works

- **Catalogue and artwork** come from YouTube Music's public InnerTube
  endpoints, called directly from the device.
- **Audio** is resolved on the device by an embedded yt-dlp extractor, so no
  Node or Python runtime has to run inside the app.
- **Lyrics** come from LRCLIB's exact and search endpoints, with the version
  whose length matches the playing track preferred.
- **Playback** uses `just_audio` with `audio_service` for background playback
  and media buttons, and a second audio engine to prepare the next song for
  gapless playback and crossfades.
- **Your data** — likes, playlists, albums, artists, history, queue, playback
  position and settings — is kept in local storage on the device using
  `shared_preferences`.

On a machine that can run it, the app can also use a local Node "melo" proxy for
catalogue and stream resolution. The endpoint is discovered from saved settings,
`--dart-define` values (`MELO_PROXY_URL`, `MELO_PROXY_TOKEN`,
`MELO_PROXY_PORT`), or a loopback handshake file; it is never compiled in.

## Development

Requirements:

- Flutter (stable channel) with Dart `^3.13.5`
- Android SDK and a JDK compatible with the Android Gradle plugin (the release
  workflow uses Temurin 21; the app compiles against Java 17)

```bash
flutter pub get
flutter run            # debug build on a connected device or emulator
flutter analyze        # static analysis
flutter test           # widget and unit tests
flutter build apk --release
```

Release signing reads `android/key.properties` (`storePassword`, `keyPassword`,
`keyAlias`, and a `storeFile` relative to `android/`). Without that file, a
release build falls back to the debug key so a fresh clone can still build.

### Layout

```
lib/
  data/       models, catalogue, legal documents
  services/   audio engines, media session, music sources, storage, updates
  state/      library, player and settings controllers
  startup/    startup stages and progress
  theme/      colours, typography and theming
  ui/         screens, player, shell, settings and shared widgets
test/         widget and unit tests
```

The music layer is a small interface: metadata requests go through a music
provider (InnerTube on the device, or the local proxy), and the player only sees
resolved stream information.

### Releases

Pushing a tag such as `v1.0.1+3` runs `.github/workflows/android-apk.yml`, which
builds and verifies a signed APK, uploads it as an artifact, and publishes it as
a GitHub release on this repository. A manual dispatch builds the APK and
publishes only when a tag is supplied.

The workflow needs the repository secrets `ANDROID_KEYSTORE_BASE64`,
`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` and
`RELEASE_TOKEN`, and reads the optional repository variable `FLUTTER_VERSION`.
Keep `version:` in `pubspec.yaml` and `AppInfo.version` in step when bumping the
version.

## Disclaimer

Melophile does not host, upload or distribute audio, and it is not a licensed
music service. It only asks third-party services for the content your device
requests. You are responsible for using it in line with the law where you live,
the terms of those services, and the rights of artists and other rights holders.
The app is provided as-is, without warranty, for personal, non-commercial
listening.

## Contact

- Email: [app.melophile@gmail.com](mailto:app.melophile@gmail.com)
- Support the project: [ko-fi.com/gregoryam](https://ko-fi.com/gregoryam)
