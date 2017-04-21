Unity Ads SDK 2.1 - In-App Purchase Analytics
=============================================

This is a guide for using in-app purchase analytics with Unity Ads SDK 2.1.

Using this will enable better value when promoting your in-app purchases with Unity Ads.

Android example:

```
    if(UnityAds.isReady()) {
        // Construct
        InAppPurchaseMetaData inAppPurchaseMetaData = new InAppPurchaseMetaData(context);

        // Mandatory fields
        inAppPurchaseMetaData.setProductId('exampleProductId');
        inAppPurchaseMetaData.setCurrency("USD");
        inAppPurchaseMetaData.setPrice(4.25);

        // Optional fields
        // Receipt ID for in-app purchases to verify purchases with Google Play
        inAppPurchaseMetaData.setReceiptPurchaseData(jsonDataAsString);
        // Android receipt signature. If using native Android use the INAPP_DATA_SIGNATURE string containing the signature of the purchase data that was signed with the private key of the developer.
        inAppPurchaseMetaData.setSignature(signatureStringForPurchase); 

        // Commit in-app purchase 
        inAppPurchaseMetaData.commit();
    }
```

iOS example:

```
    if([UnityAds isReady]) {
        // Construct
        id inAppPurchaseMetaData = [[UADSInAppPurchaseMetaData alloc] init];

        // Mandatory fields
        [inAppPurchaseMetaData setProductId:@"exampleProductId"];
        [inAppPurchaseMetaData setCurrency:@"USD"];
        [inAppPurchaseMetaData setPrice:[NSNumber numberWithDouble:4.25]];

        // Optional fields
        // Receipt data for in-app purchases to verify purchases with Apple iTunes
        [inAppPurchaseMetaData setReceiptPurchaseData:jsonDataAsString];
        // iOS receipt signature
        [inAppPurchaseMetaData setSignature:signatureStringForPurchase];

        // Commit in-app purchase
        [inAppPurchaseMetaData commit];
    }
```
