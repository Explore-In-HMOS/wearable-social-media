# SocialMedia Wearable

Smart wearable (HarmonyOS watch) social media client built on mock data: a splash screen, a menu of sections, and a tab container with the home timeline (posts, likes, comments in a bottom sheet), an explore grid with a sticky search bar, grouped notifications (likes, follows, comments) and a profile with stories, post grids and follower/following sheets. There is no backend: every service is a `Mock*Service` reading static data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map (`NavigationRouter` is the loaded page) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI, ArkData (`preferences`), ArkGraphics 2D (`drawing` color filters for tab icons), Basic Services Kit (`emitter`), Media Library Kit (`photoAccessHelper`), Remote Communication Kit (`rcp.MultipartForm`, built but never sent), Crypto Architecture (`@ohos.security.cryptoFramework` random) |
| Third-party | `dayjs` ^1.11.13 with `relativeTime` (root `oh-package.json5`) |
| Permissions | None declared in `module.json5`. `NewPostPage.ets` requests `ohos.permission.READ_IMAGEVIDEO` and `ohos.permission.READ_MEDIA` at runtime |
| Tested on | Huawei Watch 5 |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `NavigationRouter.ets` | Root `Navigation`; pushes `SplashPage`, maps `SplashPage`, `MenuPage`, `MainPage` |
| `pages/Splash.ets`, `pages/MenuPage.ets` | Splash, then the section menu that pushes `MainPage` |
| `pages/MainPage.ets` | `Tabs` with `HomePage`, `ExplorePage`, `NotificationPage`, `ProfilePage` (tab bar height 0) |
| `pages/HomePage.ets`, `pages/ExplorePage.ets`, `pages/StickyPage.ets` | Timeline with comment sheet; explore grid with sticky header |
| `pages/NotificationPage.ets`, `pages/ProfilePage.ets` | Notification groups; profile with follower/following `bindSheet` |
| `pages/NewPostPage.ets`, `EditProfilePage.ets`, `PostDetailPage.ets`, `DirectMessage*.ets`, `UserPage.ets`, `StartupPage.ets`, `ExplorePageListView.ets` | `@Entry` pages that are not in `main_pages.json` or the router map; only `DirectMessageDetailPage` is referenced (from `ChatListItem`) |
| `components/` | Post item, comment item and input, notification cells, profile and grid components, search and top bars |
| `viewmodel/` | View models that instantiate the `Mock*Service` classes |
| `service/` | Abstract service interfaces |
| `mockServices/`, `mockServices/mockData/` | Mock implementations and the static users, posts, comments, chats, notifications |
| `model/`, `model/Interface/` | Data classes and interfaces; `StorageManager.ets` wraps `preferences` |
| `utils/WaterFlowDataSource.ets` | `IDataSource` for lazy grids |
| `../resources/base/profile/router_map.json` | Navigation routes |

## Data model

- Screens read from `mockServices/mockData/*`; changing what the app shows means editing those files, not a server URL.
- `WsNotificationData`, `WsMessageResponse` and the `handleNotification` handler in `MainPage` are shaped for a WebSocket feed, but no socket is opened.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (pulls `dayjs`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. `entry/src/test/` and `entry/src/ohosTest/` hold only the template Hypium tests.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Declare in `module.json5` every permission the code requests at runtime.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
