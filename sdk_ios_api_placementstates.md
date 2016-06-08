Unity Ads SDK 2.0 - Placement States
====================================

`UnityAdsPlacementState` is an `enum` that describes the current state of a `Placement`.

| Value                                 | Explanation    |
| ------------------------------------- | -------------- |
| `kUnityAdsPlacementStateReady`        | Placement is ready to show ads. You can call show method and ad unit will open. |
| `kUnityAdsPlacementStateNotAvailable` | Current placement state is not available. SDK is not initialized or this placement has not been configured in Unity Ads admin tools. |
| `kUnityAdsPlacementStateDisabled`     | Placement is disabled. Placement can be enabled via Unity Ads admin tools. |
| `kUnityAdsPlacementStateWaiting`      | Placement is not yet ready but it will be ready in the future. Most likely reason is caching. |
| `kUnityAdsPlacementStateNoFill`       | Placement is properly configured but there are currently no ads available for the placement. |
