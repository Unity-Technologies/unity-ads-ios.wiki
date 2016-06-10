Unity Ads SDK 2.0 - Placement States
====================================

The enumerator `UnityAdsPlacementState` describes the readiness of the specified ad placement to show an ad. If an ad placement is not specified, the default ad placement is referenced instead.

| Value | Description |
| ----- | ----------- |
| `kUnityAdsPlacementStateReady` | A campaign is available and ready to be shown. |
| `kUnityAdsPlacementStateNotAvailable` | Either the SDK is not yet initialized, or the specified placement ID is invalid. For a placement ID to be valid, it must be listed among the placements for the iOS platform of your project in the [Unity Ads dashboard][1]. _**Note:** Each platform has its own list of placements. When using the same custom placement ID for both Android and iOS, the placement must be added to both platforms._ |
| `kUnityAdsPlacementStateDisabled` | The specified placement is currently disabled for the iOS platform of your project. Placement settings can be updated from the [Unity Ads dashboard][1]. |
| `kUnityAdsPlacementStateWaiting` | The specified placement is in the process of becoming ready. |
| `kUnityAdsPlacementStateNoFill` | There are no campaigns currently available. |

[1]:https://dashboard.unityads.unity3d.com
