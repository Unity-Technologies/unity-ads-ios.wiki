Unity Ads SDK 2.0 - iOS API Reference
=========================================

This is the public iOS API for Unity Ads SDK 2.0.

There are two main classes that the developer needs to complete their
integration.

### UnityAds

This is the API the developer will use to command Unity Ads. All the API
methods in UnityAds class are public and static.

#### (BOOL)isSupported

Checks if current device supports running Unity Ads. If true, device
supports Unity Ads. If false, device can't initialize or show Unity Ads.

#### (NSString *)getVersion

Get name of current Unity Ads SDK version.

#### (void)initialize:(NSString *)gameId delegate:(id<UnityAdsDelegate>)delegate

Initializes Unity Ads. Unity Ads should be initialized when app starts. Game
ID is unique identifier for a game, given by Unity Ads admin tools or Unity
editor. Delegate is UnityAdsDelegate for getting callbacks from Unity Ads.

#### (void)initialize:(NSString *)gameId delegate:(id<UnityAdsDelegate>)delegate testMode:(BOOL)testMode

Initializes Unity Ads with testmode on or off. If testmode is true, only
test ads are shown.

#### (BOOL)isReady

Check if default placement is ready to show ads. If true, default
placement is ready to show ads.

#### (BOOL)isReady:(NSString *)placementId

Check if a placement is ready to show ads. Placement ID is defined in
Unity Ads admin tools. If true, placement is ready to show ads.

#### (void)show:(UIViewController *)viewController

Show one advertisement using default placement. ViewController is the view
controller where Unity Ads will be presented from.

#### (void)show:(UIViewController *)viewController placementId:(NSString *)placementId

Show one advertisement with custom placement.  ViewController is the view
controller where Unity Ads will be presented from. Placement ID is defined in
Unity Ads admin tools.

#### (UnityAdsPlacementState)getPlacementState

Get current state of default placement. If kUnityAdsPlacementStateReady,
default placement is ready to show ads. Other states give detailed reasons why
placement is not ready. See [Unity Ads PlacementStates](sdk_ios_api_placementstates)

#### (UnityAdsPlacementState)getPlacementStateWithPlacementId:(NSString *)placementId

Get current state of a placement. Placement ID is defined in Unity Ads admin
tools. If kUnityAdsPlacementStateReady, placement is ready to show ads. Other
states give detailed reasons why placement is not ready. See [Unity Ads PlacementStates](sdk_ios_api_placementstates)

#### (BOOL)isInitialized

Checks if Unity Ads has been initialized. This might be useful for
debugging initialization problems. If true, Unity Ads has been
successfully initialized.

#### (void)setDebugMode:(BOOL)enableDebugMode

Toggles debug mode on or off. If set true, debug mode is on and there
will be lots of debug output from Unity Ads. If false, there will be
only some short log messages from Unity Ads.

#### (BOOL)getDebugMode

Get current debug mode status. If true, debug mode is on. If false,
debug mode is off.

#### (void)setDelegate:(id<UnityAdsDelegate>)delegate

Change delegate for Unity Ads callbacks.

#### (id<UnityAdsDelegate>)getDelegate

Get current delegate for Unity Ads callbacks.

### UnityAdsDelegate

This is the protocol that developer needs to implement and through
which Unity Ads SDK will report about its state to the developer.

Method | Explanation
--- | ---
(void)unityAdsReady:(NSString *)placementId | Callback that tells placement is ready to show ads. After this callback you can call UnityAds.show method for this placement.
(void)unityAdsDidStart:(NSString *)placementId | Callback for a successful start of advertisement after Unity Ads show method. If there are errors in advertisement start, Unity Ads might never call this method. Instead Unity Ads will directly call unityAdsDidFinish with error status.
(void)unityAdsDidFinish:(NSString *)placementId withFinishState:(UnityAdsFinishState)state | Callback after advertisement has closed. Each call to Unity Ads show method is guaranteed to give this callback even in all failure scenarios. See [Unity Ads FinishStates](sdk_ios_api_finishstates)
(void)unityAdsDidError:(UnityAdsError)error withMessage:(NSString *)message | Callback for different errors in Unity Ads. All errors will be logged but this method can be used as additional debugging aid. This callback can also be used for collecting statistics from different error scenarios. See [Unity Ads Errors](sdk_ios_api_errors)
