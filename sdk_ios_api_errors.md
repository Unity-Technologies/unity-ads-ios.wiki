Unity Ads SDK 2.0 - Errors
==========================

UnityAdsError is an Enum that describes the overall error that happened and was
reported to the UnityAdsDelegate.

| Value                               | Explanation |
| ----------------------------------- | ---------------------------- |
| `kUnityAdsErrorNotInitialized`      | Trying to call UnityAds when it's not initialized. |
| `kUnityAdsErrorInitializedFailed`   | Initialization of UnityAds failed. UnityAds will not function. |
| `kUnityAdsErrorInvalidArgument`     | When giving an invalid argument to UnityAds API method. |
| `kUnityAdsErrorVideoPlayerError`    | When VideoPlayer encounters an error. |
| `kUnityAdsErrorInitSanityCheckFail` | Checking the device environment for sanity failed. UnityAds will not function. |
| `kUnityAdsErrorAdBlockerDetected`   | An AdBlocker was detected. UnityAds will not function. |
| `kUnityAdsErrorFileIoError`         | Writing file to the device failed. |
| `kUnityAdsErrorDeviceIdError`       | Couldn't get DeviceID. UnityAds will not function. |
| `kUnityAdsErrorShowError`           | Error while trying to show ads. |
| `kUnityAdsErrorInternalError`       | Internal unexplainable error |
