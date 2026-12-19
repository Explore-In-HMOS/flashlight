# Flashlight

HarmonyOS smart watch app that uses the screen as a flashlight: tap the icon to fill the screen with the selected color, tap again to go back. Settings (an `ArcList` for the round screen) choose one of the preset colors or a custom color picked by touching a spectrum image, set blinking to Off, Slow (500 ms) or Fast (100 ms), and reset to the defaults (white, no blinking). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map (`route_maps.json`), `ArcList`/`ArcListItem` for the round screen |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | ArkUI, Image Kit (`image.createImageSource`, `readPixelsToBuffer` for the color picker), Ability Kit, Performance Analysis Kit (`hilog`) |
| Permissions | None declared |
| Bundle | `com.hmosdemos.wearable.flashlight` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Empty `Navigation` host, pushes `Main` |
| `entry/src/main/ets/pages/Main.ets` | Flashlight icon (opens `Flashlight` with the selected color) and settings entry |
| `entry/src/main/ets/pages/Flashlight.ets` | Full-screen color; blinking with `setInterval` between the color and black; tap returns to `Main` |
| `entry/src/main/ets/pages/FlashlightSetting.ets` | Settings `ArcList` built from `components/SettingButton.ets` |
| `entry/src/main/ets/pages/ColorOptions.ets`, `CustomColorPicker.ets` | Preset colors (`model/ColorType.ets`); custom color from pixels of `media/spectrum.png` |
| `entry/src/main/ets/pages/Flash.ets` | Blink speed choice (`model/BlinkSpeed.ets`: values are milliseconds) |
| `entry/src/main/ets/pages/Reset.ets` | Restores defaults |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Seeds AppStorage keys `flash`, `selectedColorCode`, `selectedColorName`, `selectedColorIndex`, `flashOptionIndex` |
| `entry/src/main/ets/common/Logger.ts` | `hilog` wrapper |

## How it works

- Settings live in AppStorage only; they reset when the app restarts.
- Pages that start the light use `replaceDestination({ name: 'Flashlight', param: <hex color> })`; the color arrives as the `NavDestination` param.
- The app does not change screen brightness or keep the screen on; it only paints the window.

## Build and run

1. Open the repository root in DevEco Studio 6.0.0 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- New pages need an entry in `resources/base/profile/route_maps.json` with a `@Builder` function.
- Clear the blink interval when the `Flashlight` page disappears (`stopBlinking`).
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS". The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
