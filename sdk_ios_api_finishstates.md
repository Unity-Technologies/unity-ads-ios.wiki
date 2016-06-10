Unity Ads SDK 2.0 - Finish States
=================================

The enumerator `UnityAdsFinishState` describes the result of the ad shown. The value of the finish state is passed to the [`unityAdsDidFinish`][1] callback method when the ad is closed.

| Value | Description |
| ----- | ----------- |
| `kUnityAdsFinishStateError` | An error occurred that prevented the ad from being shown. |
| `kUnityAdsFinishStateCompleted` | The ad was shown from beginning to end without error and without having been skipped. |
| `kUnityAdsFinishStateSkipped` | The ad was skipped before reaching the end. |

[1]:sdk_ios_api_reference/#unityadsdidfinish
