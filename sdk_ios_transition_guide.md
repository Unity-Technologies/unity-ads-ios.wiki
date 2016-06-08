Unity Ads SDK 2.0 - iOS Transition Guide from Unity Ads 1.5
===========================================================

Unity Ads SDK 2.0 is not compatible with Unity Ads SDK 1.5 API. However
the basic idea behind both APIs is the same. When your game starts, you
initialize Unity Ads with your game ID. When you want to show an ad, you
check if Unity Ads is ready. If it's ready, you call the show method.

#### Initializing and test mode

Unity Ads is initialized once. SDK 2.0 has a more robust network retry
logic so you can safely initialize it even without network connectivity.
SDK will request ads when network becomes available.

Initializing starts by calling `initialize` method instead of
`startWithGameId` method. Test mode is given as an argument to initialize
method and `setTestMode` method has been removed. `UnityAdsDelegate` is an
argument to `initialize` instead of having to use `setDelegate`.

#### Placements and zones

Zones are now called placements. Every zone ID will work as placement
ID. There is no technical change, only a change in naming methods and
arguments.

Instead of `setZone`, you need to give placement ID as an argument to
`isReady` and `show` method calls.

Instead of `canShow`, you should now use `isReady` and `getPlacementState`
methods. `isReady` will simply return a boolean. `getPlacementState` returns
a more detailed state for placement. If placement is not ready,
`getPlacementState` tells if the placement is waiting (caching), disabled
or there is no fill for the placement.

#### Show method

Unity Ads SDK 2.0 takes view controller argument in each show method
invocation. View controller is the one where Unity Ads will be presented
from.

#### Changes to UnityAdsDelegate

Instead of callbacks for Unity Ads initialization
(`unityAdsFetchCompleted` and `unityAdsFetchFailed`), there are callbacks
when each placement is ready to show. Whenever a placement is ready to
show ads, you will get `unityAdsReady` event with placement ID as an
argument. After that, you can call show method for the placement.

Unity Ads will call `unityAdsDidStart` and `unityAdsDidFinish` when ad unit
is opened or closed. Finish callback can be used for rewarding users. If
you get `unityAdsDidFinish` with `UnityAdsFinishState` completed status, you
know that user watched video without skipping and your game can then reward the
player.

#### Metadata

In addition to normal API methods, some extra information can be passed using
new metadata API. There are specific guides for some special use cases.

* [Guide for Server-to-Server (S2S) Redeem callbacks](sdk_metadata_s2s_callbacks)
* [Guide for mediation adapters](sdk_metadata_mediation)
