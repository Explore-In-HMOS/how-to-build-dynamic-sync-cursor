# How to Build Dynamic Sync Cursor

HarmonyOS smart watch codelab: a round-screen music remote UI that demonstrates ArkUI dynamic sync scenes and cursor/caret control. The Now Playing face scrolls between album art and transport controls (play/pause, previous, next, shuffle, repeat, volume) under an edge-hugging progress ring. The album carousel is a `Swiper` whose frame rate is set through `SwiperDynamicSyncScene`, the long title scrolls in a `Marquee` governed by `MarqueeDynamicSyncScene`, and a vinyl rotates with the playback position. Long-pressing the art opens a `Magnifier` loupe, the playlist rename screen drives the caret with `TextInputController` (Home, End, Select all, Append) and the text cursor style, and a search screen filters the song list. Playback is simulated with a timer over an in-memory track list; no audio is played. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page with four in-page screens (`AppScreen`) |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`SwiperDynamicSyncScene`, `MarqueeDynamicSyncScene`, `Magnifier`, `CircleShape`, `display`, `curves`, `getCursorController`), Input Kit (`pointer.PointerStyle`), Ability Kit, Core File Kit (backup template) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5, HarmonyOS wearable emulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Circular shell (`CircleShape` clip), screen switching between Now Playing, Album detail, Search, Playlist |
| `entry/src/main/ets/viewmodel/PlayerViewModel.ets` | `@Observed` playback state; 120 ms `setInterval` tick, repeat/shuffle, volume, playlist name, search query |
| `entry/src/main/ets/model/Track.ets` | `Track`, `RepeatMode`, `PlaybackState`, `MediaLibrary.createDefaultQueue()` |
| `entry/src/main/ets/service/DynamicSyncHub.ets` | Singleton that applies frame-rate ranges to registered swiper/marquee scenes, clamped to a master range (30 to 120, expected 120) |
| `entry/src/main/ets/service/SwiperSync.ets`, `MarqueeSync.ets` | Frame-rate profiles and presets (`SwiperSyncPresets.spring()` ...) |
| `entry/src/main/ets/service/DisplayGeometry.ets` | Round-screen size and safe square from `display` |
| `entry/src/main/ets/view/` | `AlbumArtSwiper`, `TitleMarquee`, `AlbumRotor`, `ProgressRing`, `PulseGlow`, `TransportControls`, `AlbumCover` (drawn, no images), `AlbumDetailLoupe`, `PlaylistNameEditor`, `SearchPanel` |
| `entry/src/main/ets/common/AppTheme.ets` | Color and motion tokens |

## How the sync scenes work

- A view gives its `Swiper` or `Marquee` an `.id()` and calls `DynamicSyncHub.get().bindSwiper/bindMarquee(ui, id, profile)`; the hub calls `UIContext.requireDynamicSyncScene(id)` and sets the gesture or animation frame-rate range on each returned scene.
- Views must call `DynamicSyncHub.get().unbind(...)` in `aboutToDisappear`, as `AlbumArtSwiper` and `TitleMarquee` do.
- `setMaster` re-clamps every registered scene; profile ranges are sanitized so `min <= expected <= max`.
- `AlbumDetailLoupe` binds the magnifier to the art component id in `aboutToAppear` and unbinds it on exit.
- `getCursorController().setCursor(TEXT_CURSOR)` only changes anything when a pointer device is attached.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (hvigor `modelVersion` 6.1.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
