Unity Ads SDK 2.0 - Finish States
=================================

`UnityAdsFinishState` is an `enum` that will give additional information on how the AdUnit finished.

| Value                           | Explanation |
| ------------------------------- | --- |
| `kUnityAdsFinishStateError`     | When AdUnit is closed with an error (for example VideoPlayer failed to play the video) |
| `kUnityAdsFinishStateCompleted` | When AdUnit is closed normally and ad was fully watched |
| `kUnityAdsFinishStateSkipped`   | When AdUnit is closed normally, but the user skipped the video during its playback |
