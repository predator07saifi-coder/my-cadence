# Cadence — Offline Local Music Player for Android

Cadence is a production-quality, **100% offline** local music player built with Kotlin, Jetpack Compose, Material 3, Hilt, Room, DataStore, and Media3. It plays only audio files stored on the device: **no streaming, no accounts, no ads, and no internet permission**.

## Privacy Guarantee
- `INTERNET` and `ACCESS_NETWORK_STATE` are explicitly stripped via `tools:node="remove"` in `app/src/main/AndroidManifest.xml`.
- Only scoped-storage local audio permissions are requested:
  - Android 13+: `READ_MEDIA_AUDIO` (plus optional `POST_NOTIFICATIONS` for media controls)
  - Android 8–12: `READ_EXTERNAL_STORAGE` (`maxSdkVersion="32"`)
- Album artwork is loaded strictly offline via a custom Coil `LocalArtworkFetcher` (`ContentResolver.loadThumbnail` + embedded art via `MediaMetadataRetriever`).
- Sharing uses the system share sheet (`ACTION_SEND`) with `FLAG_GRANT_READ_URI_PERMISSION`.

## Features
- **Library scanning:** Scoped-storage `MediaStore` scanner with configurable minimum track duration (default 30s), excluded folders, manual rescan, and debounced automatic rescan via `ContentObserver`.
- **Browsing:** Songs, Albums, Artists, Genres, and Folders tabs; instant search bar; sorting by title, artist, date added, or duration (ascending/descending); alphabet fast-scroll index on long lists.
- **Playback:** Media3 `ExoPlayer` + foreground `MediaLibraryService` with lock screen controls, Bluetooth/headset media buttons, Android Auto browse tree, audio focus handling (pause on calls, duck on notifications), pause on headphone unplug, gapless playback, optional crossfade (0–12s), playback speed (0.5x–2.0x), ReplayGain normalization, and queue/position resume after process death.
- **Queue:** View, drag-and-drop reorder, remove, clear, "Play next", and "Add to queue".
- **Playlists & Favorites:** Create, rename, delete, add/remove/reorder tracks, plus smart playlists (Favorites, Recently Added, Most Played, Recently Played).
- **Now Playing & Mini Player:** Pinned mini player with horizontal swipe skip expanding smoothly into full-screen Now Playing with Palette-derived dynamic background gradient.
- **Audio Extras:** 10-band equalizer (`DynamicsProcessing` on API 28+, mapped platform `Equalizer` fallback on API 26–27) with 10 presets, bass boost, and virtualizer; sleep timer (presets + end of current track); sidecar `.lrc` and embedded (`USLT` / Vorbis `LYRICS`) synced lyrics; read-only track metadata sheet.
- **Edge cases:** Soft-marks deleted/unmounted files so playlists, favorites, and play counts survive SD card removal; skips corrupted/unplayable files with a toast; falls back to filename and `"Unknown Artist"` when tags are missing.

## Architecture
```
app/src/main/java/app/cadence/music/
├── di/                 # Hilt modules (Room, Coil offline loader, repository bindings)
├── data/
│   ├── local/          # Room DB, DAOs, entities, DataStore, MediaStoreScanner/Observer, MetadataExtractor, LyricsDataSource, LocalArtworkFetcher
│   └── repository/     # Repository implementations
├── domain/
│   ├── model/          # Immutable domain models
│   ├── repository/     # Repository interfaces
│   ├── usecase/        # Scan, Favorite, Playlist use cases
│   └── util/           # QueueShuffleManager, LrcParser, ReplayGainParser, DurationFormatter
├── playback/           # CadencePlaybackService, CadencePlayerManager, AudioEffectsManager, SleepTimerManager, PlaybackServiceConnection
└── ui/
    ├── theme/          # Material 3 dynamic color + light/dark/system themes
    ├── navigation/     # Compose Navigation routes
    ├── components/     # AlbumArt, TrackListItem, MiniPlayer, FastScrollAlphabetIndex, Dialogs, PermissionScreen
    └── screens/        # Library, Detail, Playlists, Now Playing, Queue, Equalizer, Settings
```

## Setup & Build Instructions
1. Open the `Cadence/` directory in **Android Studio Ladybug/Meerkat or newer** (JDK 17 bundled).
2. Let Gradle sync using the included wrapper configuration (`Gradle 8.11.1`, `AGP 8.9.1`, `Kotlin 2.1.20`, `compileSdk 35`, `minSdk 26`).
3. Ensure an emulator or Android device has local audio files (e.g., push MP3/FLAC files to `Music/` via `adb push`).
4. Build and run commands:
   ```bash
   # Verify manifest merges without INTERNET permission
   ./gradlew :app:processDebugManifest

   # Compile & run debug build
   ./gradlew :app:assembleDebug

   # Run unit tests (Queue/Shuffle, LRC, ReplayGain, Repository, ViewModels)
   ./gradlew :app:testDebugUnitTest

   # Run Compose UI tests (requires device or emulator)
   ./gradlew :app:connectedDebugAndroidTest

   # Build R8-minified release APK
   ./gradlew :app:assembleRelease
   ```

## Assumptions (for truncated prompt items)
- **Automatic rescan:** Implemented via `ContentObserver` on `MediaStore.Audio.Media.EXTERNAL_CONTENT_URI` with 1.5s debounce.
- **Browsing tabs:** Songs, Albums, Artists, Genres, and Folders under Library, alongside Playlists and Settings in bottom navigation.
- **Background playback:** Implemented with Media3 `MediaLibraryService` + `DefaultMediaNotificationProvider` + Android Auto descriptor.

## Known Limitations
- **Crossfade implementation:** When crossfade > 0s, transitions use a smooth single-player volume ramp out/in rather than dual overlapping decoder pipelines, trading true dual-deck overlap for lower RAM/battery usage and simpler audio-effects session stability. Setting crossfade to `0s` enables native ExoPlayer gapless playback.
- **Sidecar `.lrc` lookup on API 26–28:** Sidecar `.lrc` resolution via `MediaStore.Files` + `RELATIVE_PATH` runs on Android 10+ (API 29+); embedded `USLT` and Vorbis `LYRICS` tags work across all supported API levels (26–35).
- **Equalizer hardware dependency:** On API 26–27 (or OEM routes that reject `DynamicsProcessing`), the 10 user bands map onto the hardware `Equalizer`'s available bands (often 5). Some Bluetooth/USB routes may report audio effects unavailable.
- **Gradle wrapper JAR/scripts:** Because this project was authored in a Termux environment without Java/Gradle/Android SDK installed, `gradlew` / `gradlew.bat` / `gradle-wrapper.jar` were not generated on-device. Android Studio will automatically use the configured `gradle/wrapper/gradle-wrapper.properties` (`8.11.1`) on first sync, or run `gradle wrapper` locally once.
- **Build verification status:** Source files were carefully audited manually for syntax, imports, KSP/Room queries, and API levels, but `./gradlew` compilation and test execution could not be run in this Termux environment.