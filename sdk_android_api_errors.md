Unity Ads SDK 2.0 - Errors
==========================

UnityAdsError is an Enum that describes the overall error
that happened and was reported to the IUnityAdsListener.

| Value                                           | Explanation |
| ----------------------------------------------- | ------------------------------ |
| `UnityAds.UnityAdsError.NOT_INITIALIZED`        | Trying to call UnityAds when it's not initialized. |
| `UnityAds.UnityAdsError.INITIALIZE_FAILED`      | Initialization of UnityAds failed. UnityAds will not function. |
| `UnityAds.UnityAdsError.INVALID_ARGUMENT`       | When giving an invalid argument to UnityAds API method. |
| `UnityAds.UnityAdsError.VIDEO_PLAYER_ERROR`     | When VideoPlayer encounters an error. |
| `UnityAds.UnityAdsError.INIT_SANITY_CHECK_FAIL` | Checking the device environment for sanity failed. UnityAds will not function. |
| `UnityAds.UnityAdsError.AD_BLOCKER_DETECTED`    | An AdBlocker was detected. UnityAds will not function. |
| `UnityAds.UnityAdsError.FILE_IO_ERROR`          | Writing file to the device failed |
| `UnityAds.UnityAdsError.DEVICE_ID_ERROR`        | Couldn't get DeviceID. UnityAds will not function. |
| `UnityAds.UnityAdsError.SHOW_ERROR`             | Error while trying to show ads. |
| `UnityAds.UnityAdsError.INTERNAL_ERROR`         | Internal error |
