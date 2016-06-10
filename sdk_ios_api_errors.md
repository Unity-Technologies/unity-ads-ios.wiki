Unity Ads SDK 2.0 - Errors
==========================

The enumerator `UnityAdsError` is used to describe errors that may occur with Unity Ads. Errors are reported by implementations of `UnityAdsDelegate`.

| Value | Description |
| ----- | ----------- |
| `kUnityAdsErrorNotInitialized` | An attempt to show an ad was made before Unity Ads was initialized. |
| `kUnityAdsErrorInitializedFailed` | Some condition prevented Unity Ads from being initialized. |
| `kUnityAdsErrorInvalidArgument` | An invalid value was passed to the Unity Ads API. |
| `kUnityAdsErrorVideoPlayerError` | An error was encountered during video playback. |
| `kUnityAdsErrorInitSanityCheckFail` | The device environment sanity check failed. _Unity Ads will not function._ |
| `kUnityAdsErrorAdBlockerDetected` | An ad blocker was detected running on device. _Unity Ads will not function._ |
| `kUnityAdsErrorFileIoError` | An error occurred while attempting to write a file to device storage. |
| `kUnityAdsErrorDeviceIdError` | The device ID was not found or was invalid. _Unity Ads will not function._ |
| `kUnityAdsErrorShowError` | An attempt to show an ad failed before the video started. |
| `kUnityAdsErrorInternalError` | Some other internal error occurred. |
