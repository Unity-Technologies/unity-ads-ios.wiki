Unity Ads SDK 2.0 - Android API Reference
=========================================

This is the public Android API for Unity Ads SDK 2.0.

There are two main classes that the developer needs to complete their
integration.

### UnityAds

This is the API the developer will use to command Unity Ads. All the API
methods in UnityAds class are public and static.

#### boolean isSupported()

Checks if current device supports running Unity Ads. If true, device
supports Unity Ads. If false, device can't initialize or show Unity Ads.

#### String getVersion()

Get name of the current Unity Ads SDK version.

#### void initialize(final Activity activity, final String gameId, IUnityAdsListener listener)

Initializes Unity Ads. Unity Ads should be initialized when app starts.
Activity is the current Android activity of calling app. Game ID is
unique identifier for a game, given by Unity Ads admin tools or Unity
editor. Listener is IUnityAdsListener for getting callbacks from Unity
Ads.

#### void initialize(final Activity activity, final String gameId, final IUnityAdsListener listener, final boolean testmode)

Initializes Unity Ads with testmode on or off. If testmode is true, only
test ads are shown.

#### boolean isReady()

Check if default placement is ready to show ads. If true, default
placement is ready to show ads.

#### boolean isReady(String placementId)

Check if a placement is ready to show ads. Placement ID is defined in
Unity Ads admin tools. If true, placement is ready to show ads.

#### void show(final Activity activity)

Show one advertisement using default placement. Activity is the current
Android activity of calling app.

#### void show(final Activity activity, String placementId)

Show one advertisement with custom placement. Activity is the current
Android activity of calling app. Placement ID is defined in Unity Ads
admin tools.

#### PlacementState getPlacementState()

Get current state of default placement. If PlacementState.READY, default
placement is ready to show ads. Other states give detailed reasons why
placement is not ready. See [Unity Ads PlacementStates](sdk_android_api_placementstates)

#### PlacementState getPlacementState(String placementId)

Get current state of a placement. Placement ID is defined in Unity Ads
admin tools. If PlacementState.READY, placement is ready to show ads.
Other states give detailed reasons why placement is not ready. See
[Unity Ads PlacementStates](sdk_android_api_placementstates)

#### boolean isInitialized()

Checks if Unity Ads has been initialized. This might be useful for
debugging initialization problems. If true, Unity Ads has been
successfully initialized.

#### void setDebugMode(boolean debugMode)

Toggles debug mode on or off. If set true, debug mode is on and there
will be lots of debug output from Unity Ads. If false, there will be
only some short log messages from Unity Ads.

#### boolean getDebugMode()

Get current debug mode status. If true, debug mode is on. If false,
debug mode is off.

#### void setListener(IUnityAdsListener listener)

Change listener for IUnityAdsListener callbacks.

#### IUnityAdsListener getListener()

Get current listener for IUnityAdsListener callbacks.

### IUnityAdsListener

This is the Interface that developer needs to implement and through
which Unity Ads SDK will report about its state to the developer.

Method | Explanation
--- | ---
void onUnityAdsReady(String placementId) | Callback that tells placement is ready to show ads. After this callback you can call UnityAds.show method for this placement.
void onUnityAdsStart(String placementId) | Callback for a successful start of advertisement after UnityAds.show. If there are errors in advertisement start, Unity Ads might never call this method. Instead Unity Ads will directly call onUnityAdsFinish with error status.
void onUnityAdsFinish(String placementId, UnityAds.FinishState result) | Callback after advertisement has closed. Each call to UnityAds.show is guaranteed to give this callback even in all failure scenarios. See [Unity Ads FinishStates](sdk_android_api_finishstates)
void onUnityAdsError(UnityAds.UnityAdsError error, String message) | Callback for different errors in Unity Ads. All errors will be logged but this method can be used as additional debugging aid. This callback can also be used for collecting statistics from different error scenarios. See [Unity Ads Errors](sdk_android_api_errors)
