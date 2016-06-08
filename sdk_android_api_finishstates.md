Unity Ads SDK 2.0 - Finish States
=================================

Unity Ads `FinishStates` is an `enum` that will give additional
information of how the AdUnit finished.

| Value                            | Explanation  |
| -------------------------------- | ------------ |
| `UnityAds.FinishState.ERROR`     | When AdUnit is closed with an error (for example VideoPlayer failed to play the video) |
| `UnityAds.FinishState.COMPLETED` | When AdUnit is closed normally |
| `UnityAds.FinishState.SKIPPED`   | When AdUnit is closed normally, but the user skipped the video during its playback |
