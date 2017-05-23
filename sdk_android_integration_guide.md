Unity Ads SDK 2.0 - Android Integration Guide
=============================================

A native Android integration example is available [here][3]. You can also check out [integration tutorial video][5] for Android.

If you are upgrading your integration from Unity Ads 1.5.x, please refer to the [Android transition guide](sdk_android_transition_guide) instead.

The following are steps for integrating the Unity Ads SDK in Android Studio.

1. Download the [latest release][2] binaries from GitHub, specifically **unity-ads.aar**.
*  Create or open your existing Android project in Android Studio.
*  Add new module and import **unity-ads.aar**. Name the module "unity-ads" for example.
*  Open Module Settings for the app and add "unity-ads" module as a dependency.
*  Add the following imports to your java Activity file:
  * `import com.unity3d.ads.IUnityAdsListener;`
  * `import com.unity3d.ads.UnityAds;`
*  Add `implements IUnityAdsListener` to your class, and have Android Studio generate the required callback methods
*  If you need to know when your placement state changes or when the download button is clicked in the end-screen, you can instead of `com.unity3d.ads.IUnityAdsListener` import `com.unity3d.ads.mediation.IUnityAdsExtendedListener` and implement the required methods.
  * The extends listener contains two additional callback methods compared to the standard listener:
    * `onUnityAdsPlacementStateChanged(String placementId, UnityAds.PlacementState oldState, UnityAds.PlacementState newState);`. This callback method is triggered whenever a placements state changes for example from WAITING to READY.
    * `onUnityAdsClick(String placementId)`. This callback method will be triggered whenever a user clicks the download button in the ad.
*  Within the activity that implements `IUnityAdsListener` or `IUnityAdsExtendedListener`, initialize Unity Ads by calling `UnityAds.initialize(this, gameId, this)` where `gameId` is a String value set to the game ID of the Android platform, found under your project in the [Unity Ads dashboard][1].
   _**Note:** Unity Ads is only initialized once. SDK 2.0 has a more robust network retry logic. So you can safely initialize even without network connectivity. The SDK will request ads when the network becomes available._
*  The following code will then show an ad for your _default_ placement:  
   `if (UnityAds.isReady()) { UnityAds.show(this); }`

Unity Ads SDK 2.0 takes activity argument in each show method invocation (`this` in the above example).

See [Unity Ads Android API reference](sdk_android_api_reference) for more information on the API, e.g. showing ads for different placements and refer to [the example application][4] for an example on how to implement the Unity Ads SDK into your project.

## Integrating without Android Studio

If you can't use the AAR packages with your build system, we also provide the same resources in a ZIP file, **unity-ads.zip** in GitHub releases. You need to do three things to use Unity Ads successfully.

* Include **classes.jar** in your build.
* Manually merge manifest from **AndroidManifest.xml**. Make sure you include both `AdUnitActivity` and `AdUnitSoftwareActivity` activities. You also need to add `INTERNET` and `ACCESS_NETWORK_STATE` permissions.
* If you are using ProGuard, add all lines from **proguard.txt** to your ProGuard configuration.

## Advanced Use Cases

Some advanced use cases can be handled using the Unity Ads 2.0 MetaData framework. Please refer to the following guides for more information:

* [Guide for Server-to-Server (S2S) Redeem callbacks](sdk_metadata_s2s_callbacks)
* [Guide for mediation adapters](sdk_metadata_mediation)

[1]:https://dashboard.unityads.unity3d.com
[2]:https://github.com/Unity-Technologies/unity-ads-android/releases/latest
[3]:https://github.com/Unity-Technologies/unity-ads-android/tree/master/app
[4]:https://github.com/Unity-Technologies/unity-ads-android/blob/master/app/src/main/java/com/unity3d/ads/example/UnityAdsExample.java
[5]:https://www.youtube.com/watch?v=MNdJ0KWlYPw
