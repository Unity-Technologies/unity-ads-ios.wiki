Unity Ads SDK 2.0 - Server-to-Server (S2S) Redeem Callbacks
===========================================================

This is a guide for using server-to-server redeem callbacks with Unity Ads SDK
2.0. This guide covers only SDK documentation.

Full guide to [Server-to-server (S2S) Redeem Callbacks](http://unityads.unity3d.com/help/monetization/s2s-redeem-callbacks) in Unity Ads documentation.

To use S2S callbacks, you need to set server ID (`sid`) before showing an ad. This is done with PlayerMetaData API class.

Android example:

```
    if(UnityAds.isReady()) {
        PlayerMetaData playerMetaData = new PlayerMetaData(context);
        playerMetaData.setServerId("example");
        playerMetaData.commit();

        UnityAds.show(activity);
    }
```

iOS example:

```
    if([UnityAds isReady]) {
        id playerMetaData = [[UADSPlayerMetaData alloc] init];
        [playerMetaData setServerId:@"example"];
        [playerMetaData commit];

        [UnityAds show:self];
    }
```
