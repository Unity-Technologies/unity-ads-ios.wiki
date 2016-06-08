Unity Ads SDK 2.0 - Placement States
====================================

`UnityAds.PlacementState` is an `enum` that describes the current state of a `Placement`.

| Value                                   | Explanation     |
| --------------------------------------- | --------------- |
| `UnityAds.PlacementState.READY`         | Placement is ready to show ads. You can call show method and ad unit will open. |
| `UnityAds.PlacementState.NOT_AVAILABLE` |  Current placement state is not available. SDK is not initialized or this placement has not been configured in Unity Ads admin tools. |
| `UnityAds.PlacementState.DISABLED`      | Placement is disabled. Placement can be enabled via Unity Ads admin tools. |
| `UnityAds.PlacementState.WAITING`       | Placement is not yet ready but it will be ready in the future. Most likely reason is caching. |
| `UnityAds.PlacementState.NO_FILL`       | Placement is properly configured but there are currently no ads available for the placement. |
