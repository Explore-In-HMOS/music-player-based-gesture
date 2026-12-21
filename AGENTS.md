# Music Player (Based Hand Gestures)

HarmonyOS smart watch music player built for focus-based, touch-free control: the page activates the focus controller and makes the previous, play/pause and next buttons focusable, so the watch's system gesture navigation can move focus and click them. The digital crown skips tracks, and a volume dialog changes media volume through `AVVolumePanel` with crown or tap. It plays four MP3 files bundled in `rawfile/` with AVPlayer, an AVSession and an audio playback continuous task. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); model version 5.1.0 |
| Kits | Media Kit (`media.AVPlayer`), AVSession Kit, Audio Kit (`AudioVolumeGroupManager`, `AVVolumePanel`), Background Tasks Kit, Image Kit, Localization Kit |
| SysCaps | `SystemCapability.Multimedia.Audio.Volume` added in `entry/src/main/syscap.json` |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING` |
| Tested on | Huawei Watch 5 (README) |
| Bundle name | `com.hmosdemos.wearable.music_player_based_gesture` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Loads the song list into `AppStorage`, creates `MediaController` and `CustomAudioManager`, shows `PlaybackPage` |
| `entry/src/main/ets/pages/PlaybackPage.ets` | Title, progress, focusable control buttons (`defaultFocus` on play/pause), `onDigitalCrown` skip, volume button |
| `entry/src/main/ets/common/util/CustomDialogVolume.ets` | Volume dialog: hidden `AVVolumePanel` driven by `volumeLevel`, capsule `Progress`, crown and tap steps |
| `entry/src/main/ets/audio/CustomAudioManager.ets` | Reads current, min and max media volume |
| `entry/src/main/ets/audio/MediaController.ets` | AVPlayer singleton: load from rawfile, play, pause, resume, next/previous |
| `entry/src/main/ets/audio/AVSessionController.ets`, `BackgroundUtil.ets` | AVSession metadata and controls, `startBackgroundRunning(AUDIO_PLAYBACK)` |
| `entry/src/main/ets/common/constants/MusicData.ets` | The four songs |
| `entry/src/main/resources/rawfile/*.mp3` | Bundled audio |

## Gotchas

- Focus handling is the core of the sample: keep `getFocusController().activate(true, false)` in `aboutToAppear` and `focusable(true)` on every control, or gesture navigation has nothing to move to.
- `EntryAbility` in `module.json5` has no `backgroundModes: ["audioPlayback"]`, and the permission's `usedScene` names `WearableAbility`, which does not exist; background playback fails until the module declares the mode.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch; hand gestures need a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
