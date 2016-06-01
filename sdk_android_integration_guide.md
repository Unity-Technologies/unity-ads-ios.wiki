Unity Ads SDK 2.0 - Android Integration Guide
=============================================

An example of Android integration can be found [here](https://github.com/Unity-Technologies/unity-ads-android/tree/master/app)

* Go to <https://github.com/Unity-Technologies/unity-ads-android> and download latest release binaries (.aar file)
* Create or open your existing Android project in Android Studio
* Add new module and import the .aar file. Name the module e.g. "unity-ads"
* Open Module Settings for app and add "unity-ads" module as dependency
* Add following imports to your java Activity file:

```
import com.unity3d.ads.IUnityAdsListener;
import com.unity3d.ads.UnityAds;
```
* Add `implements IUnityAdsListener` to your class, and have Android Studio generate the required callback methods
* Initialize Unity Ads by calling (in this case activity implements `IUnityAdsListener`):

```
UnityAds.initialize(this, "(game id)", this);
```

* Following code will then show an ad for your default placement:

```
if (UnityAds.isReady()) {
    UnityAds.show(this);
}
```

See [Unity Ads Android API reference](sdk_android_api_reference) for more information on the API, e.g. showing ads for different placements and refer to [the example application](https://github.com/Unity-Technologies/unity-ads-android/blob/master/app/src/main/java/com/unity3d/ads/example/UnityAdsExample.java) for an example on how to implement the Unity Ads SDK into your project.

Some advanced use cases are handled with Unity Ads 2.0 metadata framework. There are specific guides on how to use them.

* [Guide for Server-to-Server (S2S) Redeem callbacks](sdk_metadata_s2s_callbacks)
* [Guide for mediation adapters](sdk_metadata_mediation)
