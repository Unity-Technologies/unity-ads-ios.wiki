Unity Ads SDK 2.0 - Android Transition Guide from Unity Ads 1.5
===============================================================

Unity Ads SDK 2.0 is not compatible with Unity Ads SDK 1.5 API. However
the basic idea behind both APIs is the same. When your game starts, you
initialize Unity Ads with your game ID. When you want to show an ad, you
check if Unity Ads is ready. If it's ready, you call show method.

#### Initializing and test mode

Unity Ads is initialized once. SDK 2.0 has more robust network retry
logic so you can safely initialize even without network connectivity.
SDK will request ads when network becomes available.

Test mode is now given as initialize method argument. There is no
setTestMode method.

#### Placements and zones

Zones are now called placements. Every zone ID will work as placement
ID. There is no technical change, only a change in naming methods and
arguments.

Instead of setZone, you need to give placement ID as an argument to
isReady and show method calls.

Instead of canShow, you should now use isReady and getPlacementState
methods. isReady will simply return a boolean. getPlacementState returns
a more detailed state for placement. If placement is not ready,
getPlacementState tells if the placement is waiting (caching), disabled
or there is no fill for the placement.

#### Show method and activity handling

Unity Ads SDK 2.0 takes activity argument in each show method
invocation. You should use the current activity as argument. There is
no need to call changeActivity method any longer. That method has been
removed.

#### Changes to IUnityAdsListener

Instead of callbacks for Unity Ads initialization (onFetchComplete and
onFetchFailed), there are callbacks when each placement is ready to
show. Whenever a placement is ready to show ads, you will get
onUnityAdsReady with placement ID as an argument. After that, you can
call show method for the placement.

Ad unit start and close events are handled by onUnityAdsStart and
onUnityAdsFinish callbacks. If you want to reward the user for watching
an ad, you should use onUnityAdsFinish event and check
UnityAds.FinishState. That way you can verify that user completed
watching the video instead of skipping it.

#### Metadata

In addition to normal API methods, some extra information can be passed using 
new metadata API. There are specific guides for some special use cases.

* [Guide for Server-to-Server (S2S) Redeem callbacks](sdk_metadata_s2s_callbacks)
* [Guide for mediation adapters](sdk_metadata_mediation)
