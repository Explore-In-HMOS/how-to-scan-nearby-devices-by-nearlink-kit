# How To Scan Nearby Devices With NearLink

HarmonyOS smart watch codelab for NearLink Kit discovery: the app requests NearLink access, checks whether NearLink is on, and a Start/Stop button runs `scan.startScan` with a manufacturer ID filter. Found devices are listed in a dark scrollable list with name, address and RSSI, deduplicated by address. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (root is a `NavDestination` with the title bar hidden) |
| SDK | HarmonyOS 5.1.0(18) compatible (`build-profile.json5`, no target set); hvigor model 5.1.0 |
| Kits | NearLink Kit (`@kit.NearLinkKit` `scan`, `manager`), Ability Kit (`abilityAccessCtrl`), ArkUI (`promptAction`), Performance Analysis Kit (`hilog`), Basic Services Kit |
| Permissions | `ohos.permission.ACCESS_NEARLINK` and `ohos.permission.ACCESS_BLUETOOTH` (both requested at start), `ohos.permission.DISTRIBUTED_DATASYNC` (declared, not used by the code) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole sample: permission request, `manager.getState()`, start/stop scan, `deviceFound` handler, device list |
| `entry/src/main/resources/base/element/string.json` | UI texts, toast, log messages, `rssi_format` (`%d dBm`) |

## Scanning notes

- The scan filter is `{ manufacturerId: 4567 }` (`targetManufacturerId`), so only NearLink devices advertising that manufacturer ID show up. Change or drop the filter to list other devices.
- NearLink state is read once after the permission request; if NearLink is off, Start shows a toast and does nothing. There is no state-change listener.
- `deviceFound` replaces an existing entry by address; the `ForEach` key is the address alone, so a changed RSSI for a known device may not redraw. Include `rssi` in the key if live RSSI matters.
- `aboutToDisappear` stops the scan; `stopScan` also removes the `deviceFound` listener.
- NearLink needs hardware support; it does not work in the emulator.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a NearLink-capable watch with NearLink turned on. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep `requestPermissions` in `module.json5` in step with the permissions the code requests.
- Keep code comments in English.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
