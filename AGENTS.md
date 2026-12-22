# How To Implement Battery Indicator

SportWatch codelab that reads the battery level with `@system.battery` and shows it as a number with a matching battery icon. One page; the level is read once when the page opens. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 6.1.1(24) target, 6.0.0(20) compatible (`build-profile.json5`) |
| System modules | `@system.battery` (`getStatus`) |
| Permissions | None |
| Devices | Listed as supported in the README: Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list |
| `entry/src/main/js/MainAbility/common/helpers/batteryHelper.js` | Reads the level, writes `batteryLevel` and `batteryIcon` to the page, builds the icon path |
| `entry/src/main/js/MainAbility/common/icons/dark/`, `entry/src/main/js/MainAbility/common/icons/light/` | `battery_0` to `battery_100` in steps of 10, each as `.png` and `.svg` |
| `entry/src/main/js/MainAbility/pages/index/` | Page: icon and number; `index.js` calls the helper in `onInit` |

## How the indicator works

- `status.level` is a fraction from 0 to 1; the helper multiplies it by 100 and rounds.
- `resolveIcon(levelPercent, theme)` rounds to the nearest 10 and returns `/common/icons/<theme>/battery_<step>.png`. Every step needs a file in both theme folders.
- `updateStatus` always passes `dark`. The `light` icons are included but unused; there is no theme detection.
- There is no polling or subscription: the value stays as it was at page start. Call `updateStatus(this)` again to refresh it.
- The page loads the PNG files; the SVG files are not referenced.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Set it up under File > Project Structure > Signing Configs before installing on a watch.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Runs in the emulator or on a SportWatch. Setup: [Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator), [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: `@system.*` modules and HML components, no `@kit.*` imports, no ArkUI components.
- Keep battery access in `batteryHelper.js`; the page only binds the results.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of text in `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
