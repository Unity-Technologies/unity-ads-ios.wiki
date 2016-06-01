Unity Ads SDK 2.0 - iOS Integration Guide
=========================================

An example of iOS integration can be found [here](https://github.com/Unity-Technologies/unity-ads-ios/tree/master/UnityAdsExample)

In the example below, we'll be using Swift and simply implement all the required methods directly in the view controller.

* Go to <https://github.com/Unity-Technologies/unity-ads-ios> and download latest release binaries (.framework file)
* Create or open your existing iOS project in Xcode
* Drag the UnityAds.framework file into your project
* Add following import to your view controller file:

```
import UnityAds
```

* Implement `UnityAdsDelegate` in view controller, like this:

```
class ViewController: UIViewController, UnityAdsDelegate {
```

* Add the following methods to implement the required delegates on the view controller class:

```
func unityAdsReady(placementId: String) {
}

func unityAdsDidStart(placementId: String) {
}

func unityAdsDidError(error: UnityAdsError, withMessage message: String) {
}

func unityAdsDidFinish(placementId: String, withFinishState state: UnityAdsFinishState) {
}
```

* Now we can initialize Unity Ads, by calling

```
UnityAds.initialize("(game id)", delegate: self)
```

* And finally show an ad using

```
if (UnityAds.isReady()) {
    UnityAds.show(self)
}
```

See [Unity Ads iOS API reference](sdk_ios_api_reference) for more information on the API, e.g. showing ads for different placements and refer to [the example application](https://github.com/Unity-Technologies/unity-ads-ios/blob/master/UnityAdsExample/ViewController.swift) for an example on how to implement the Unity Ads SDK into your iOS project.

Some advanced use cases are handled with Unity Ads 2.0 metadata framework. There are specific guides on how to use them.

* [Guide for Server-to-Server (S2S) Redeem callbacks](sdk_metadata_s2s_callbacks)
* [Guide for mediation adapters](sdk_metadata_mediation)
