Unity Ads SDK 2.0 - iOS Integration Guide
=========================================

A native iOS integration example is available [here][3]. You can also check out integration tutorial videos for [Objective-C][5] and [Swift][6].

If you are upgrading your integration from Unity Ads 1.5.x, please refer to the [iOS transition guide](sdk_ios_transition_guide) instead.

In the example below, we'll be using Swift and simply implement all the required methods directly in the view controller.

1. Download the [latest release][2] binaries from GitHub, specifically the **UnityAds.framework.zip**.
* Create or open your existing iOS project in Xcode.
* Unzip and drag the **UnityAds.framework** file into your project.
* Add `import UnityAds` to your view controller file.
* Implement `UnityAdsDelegate` in view controller:  
  `class ViewController: UIViewController, UnityAdsDelegate`
* If you need to know when your placement state changes or when the download button is clicked in the end-screen, instead of implementing UnityAdsDelegate import UnityAdsExtended.h and implement UnityAdsExtendedDelegate in view controller.
* Add the following methods to implement the required delegates on the view controller class:
  * `func unityAdsReady(placementId: String) {}`
  * `func unityAdsDidStart(placementId: String) {}`
  * `func unityAdsDidError(error: UnityAdsError, withMessage message: String) {}`
  * `func unityAdsDidFinish(placementId: String, withFinishState state: UnityAdsFinishState) {}`
* If you are using the UnityAdsExtendedDelegate also implement the following methods:
  * `func unityAdsPlacementStateChanged(placementId: String, oldState: UnityAdsPlacementState, newState: UnityAdsPlacementState) {}`. This callback method is triggered whenever a placements state changes for example from WAITING to READY.
  * `func unityAdsDidClick(placementId: String) {}`. This callback method will be triggered whenever a user clicks the download button in the ad.
* Initialize Unity Ads, by calling `UnityAds.initialize(gameId, delegate: self)` where `gameId` is a String value set to the game ID of the iOS platform, found under your project in the [Unity Ads dashboard][1].  
  _**Note:** Unity Ads is only initialized once. SDK 2.0 has a more robust network retry logic. So you can safely initialize even without network connectivity. The SDK will request ads when the network becomes available._
* The following code will then show an ad for your _default_ placement:
  `if (UnityAds.isReady()) { UnityAds.show(self) }`

Unity Ads SDK 2.0 takes view controller argument in each show method (`self` in the above example).

See [Unity Ads iOS API reference](sdk_ios_api_reference) for more information on the API, e.g. showing ads for different placements and refer to [the example application][4] for an example on how to implement the Unity Ads SDK into your iOS project.

## Advanced Use Cases

Some advanced use cases can be handled using the Unity Ads 2.0 MetaData framework. Please refer to the following guides for more information:

* [Guide for Server-to-Server (S2S) Redeem callbacks](sdk_metadata_s2s_callbacks)
* [Guide for mediation adapters](sdk_metadata_mediation)

[1]:https://dashboard.unityads.unity3d.com
[2]:https://github.com/Unity-Technologies/unity-ads-ios/releases/latest
[3]:https://github.com/Unity-Technologies/unity-ads-ios/tree/master/UnityAdsExample
[4]:https://github.com/Unity-Technologies/unity-ads-ios/blob/master/UnityAdsExample/ViewController.swift
[5]:https://www.youtube.com/watch?v=T6VIC5E_Wt0
[6]:https://www.youtube.com/watch?v=Dhxivc9wWZ8
