Unity Ads SDK 2.0 - Mediation network guide
===========================================

If you are mediating Unity Ads 2.0 on a mediation network, you need to set some
metadata to use Unity Ads. There is a special MediationMetaData API to help
with this.

Before initializing Unity Ads, mediation adapter should set

* Mediation network name
* Mediation adapter version

Before showing an ad, mediation adapter should set

* Mediation ordinal, telling how many ads have been shown in the game session, including other ad networks

Example: Mediation adapter has shown two ads from other networks. Now it's
showing one from Unity Ads. It's the third ad in the game session so the
mediation ordinal should be 3.

Android init example:

```
    MediationMetaData mediationMetaData = new MediationMetaData(context);
    mediationMetaData.setName("Example mediation network");
    mediationMetaData.setVersion("1.2.3");
    mediationMetaData.commit();

    UnityAds.initialize(...);
```

Android show example:

```
    if(UnityAds.isReady()) {
        MediationMetaData mediationMetaData = new MediationMetaData(context);
        mediationMetaData.setOrdinal(getSessionAdCount());
        mediationMetaData.commit();

        UnityAds.show(activity);
    }
```

iOS init example:

```
    id mediationMetaData = [[UADSMediationMetaData alloc] init];
    [mediationMetaData setName:@"Example mediation network"];
    [mediationMetaData setVersion:@"1.2.3"];
    [mediationMetaData commit];

    [UnityAds initialize:...];
```

iOS show example:

```
    if([UnityAds isReady]) {
        id mediationMetaData = [[UADSMediationMetaData alloc] init];
        [mediationMetaData setOrdinal:1];
        [mediationMetaData commit];
        [UnityAds show:self];
    }
```
