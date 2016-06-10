Unity Ads SDK 2.0 - Finish States
=================================

The enumerator `UnityAds.FinishState` describes the result of the ad shown. The value of the finish state is passed to the [`onUnityAdsFinish`][1] callback method when the ad is closed.

## UnityAds.FinishState

public enum **FinishState**

| Value | Description |
| ----- | ----------- |
| `ERROR` | An error occurred that prevented the ad from being shown. |
| `COMPLETED` | The ad was shown from beginning to end without error and without having been skipped. |
| `SKIPPED` | The ad was skipped before reaching the end. |


[1]:sdk_android_api_reference/#iunityadslisteneronunityadsfinish
