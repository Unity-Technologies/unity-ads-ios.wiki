Unity Ads SDK 2.0 - Errors
==========================

The enumerator `UnityAds.UnityAdsError` is used to describe errors that may occur with Unity Ads. Errors are reported by implementations of `IUnityAdsListener`.

## UnityAds.UnityAdsError

public enum **UnityAdsError**

| Value | Description |
| ----- | ----------- |
| `NOT_INITIALIZED` | An attempt to show an ad was made before Unity Ads was initialized. |
| `INITIALIZE_FAILED` | Some condition prevented Unity Ads from being initialized. |
| `INVALID_ARGUMENT` | An invalid value was passed to the Unity Ads API. |
| `VIDEO_PLAYER_ERROR` | An error was encountered during video playback. |
| `INIT_SANITY_CHECK_FAIL` | The device environment sanity check failed. _Unity Ads will not function._ |
| `AD_BLOCKER_DETECTED` | An ad blocker was detected running on device. _Unity Ads will not function._ |
| `FILE_IO_ERROR` | An error occurred while attempting to write a file to device storage. |
| `DEVICE_ID_ERROR` | The device ID was not found or was invalid. _Unity Ads will not function._ |
| `SHOW_ERROR` | An attempt to show an ad failed before the video started. |
| `INTERNAL_ERROR` | Some other internal error occurred. |
