# How To Build Web Download Manager

HarmonyOS smart watch codelab for ArkWeb downloads. A hidden 1 x 1 `Web` component attaches a `WebviewController`, and a singleton service sets a `WebDownloadDelegate` on it, starts downloads with `controller.startDownload(url)`, saves each `WebDownloadItem` into the app's `filesDir`, and exposes pause, resume, cancel and restart with progress from `getPercentComplete()`. The UI is a vertical `ArcSwiper` of five pages: a demo "Invoke" action, a manifest sync that POSTs a 100 KB payload with `@ohos.net.http`, the download page with a progress ring and arc buttons, an activity list of finished, canceled and failed downloads, and a system status page showing whether the web engine is attached. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with `ArcSwiper`, `ArcButton`, `ArcList` |
| SDK | Target HarmonyOS 5.1.0(18), compatible 5.0.5(17) (`build-profile.json5`) |
| Kits | ArkWeb (`@ohos.web.webview`: `WebviewController`, `WebDownloadDelegate`, `WebDownloadItem`), Network Kit (`@ohos.net.http`), ArkUI; `WebManager.ets` also uses Background Tasks Kit and `WebHttpBodyStream` |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.KEEP_BACKGROUND_RUNNING` (`inuse`) |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Root: `DownloadEngineHost` behind an `ArcSwiper` of the five pages below |
| `entry/src/main/ets/components/DownloadEngineHost.ets` | Hidden `Web` component; on `onControllerAttached` initializes the service and sets `engineState` |
| `entry/src/main/ets/services/WebDownloadService.ets` | `appWebDownloadService` singleton: delegate callbacks, snapshot and activity listeners, start/pause/resume/cancel/restart |
| `entry/src/main/ets/model/DownloadTypes.ets` | `DownloadStatus`, `DownloadSnapshot`, `DownloadActivityRecord` |
| `entry/src/main/ets/pages/wearable/InvokePage.ets` | Local "Invoke" demo action with a feedback overlay |
| `entry/src/main/ets/pages/wearable/ManifestSyncPage.ets` | HTTP POST of a 100 KB text payload, shows response code or error |
| `entry/src/main/ets/pages/wearable/DownloadControlPage.ets` | Progress ring and controls; downloads to `offline_map_test.mp4` |
| `entry/src/main/ets/pages/wearable/ActivityPage.ets` | `ArcList` of download records from `subscribeActivity` |
| `entry/src/main/ets/pages/wearable/SystemStatusPage.ets` | Web engine and download service status |
| `entry/src/main/ets/pages/WebManager.ets`, `pages/wearable/OverviewPage.ets`, `pages/Home/Home.ets`, `viewModel/`, `components/CommonConstants.ets` | Not reachable from `Index.ets` (`main_pages.json` lists only `pages/Index`, `route_map.json` is empty); `WebManager.ets` holds the `WebDownloadManager`, `WebHttpBodyStream` and background running code |

## Before it runs

- Every URL is the placeholder `'xxxxx'`: the `Web` `src` in `DownloadEngineHost.ets`, the download URL in `DownloadControlPage.ets` (`startMapDownload`) and the POST endpoint in `ManifestSyncPage.ets`. The unused `OverviewPage.ets` and `WebManager.ets` have their own placeholders.
- The download URL must serve a file the web engine treats as a download; the watch needs internet access.

## How downloads work

- The service is a module-level singleton; pages call `subscribe` / `subscribeActivity` and must call the returned unsubscribe function when they disappear.
- `startDownload` sets the target path `filesDir/<fileName>` before calling `controller.startDownload`; `onBeforeDownload` calls `item.start(filePath)`.
- A cancel triggers `onDownloadFailed`; the service ignores that failure when the status is already `Canceled`. Each download session records at most one activity entry.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit real endpoint URLs with credentials, or signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
