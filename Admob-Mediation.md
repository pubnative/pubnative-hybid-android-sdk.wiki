To use **HyBid SDK** directly in Admob Mediation you will need to integrate the Google Ads SDK and the Hybid SDK into your app.

## Integrate Admob SDK

To integrate Admob SDK into your app you should follow the instructions in their [website](https://developers.google.com/admob/android/quick-start).

## Integrate HyBid SDK

To integrate the HyBid SDK follow the instruction in the [integration](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration) page.

You also need to import the **Admob Adapters** module from the HyBid SDK:

``` groovy
implementation 'net.pubnative:hybid.sdk:2.16.2'
implementation 'net.pubnative:hybid.adapters.admob:2.16.2'
```

## Code sample
You can find a demo app with code samples for this type of integration [here](https://github.com/pubnative/hybid-android-admob-mediation-demo).

## Set up the placements on Admob Dashboard

To set up the HyBid Adapters in the Admob mediation you need to follow a few steps. 

If you already have an app and ad units created then you can skip these steps.

### Create app

Create a new app in the Admob Dashboard

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-001.png)

If your app is published you can look it up using the package name from the Play Store.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-002.png)

Otherwise just enter the basic information on the dialog.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-003.png)

Use the app ID you are given to initialize the Admob SDK on the app's *AndroidManifest.xml* file as specified in the documentation.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-004.png)

### Create banner ad unit

Create a new ad unit and set up the format as **Banner**

In Admob, *Banner*, *Medium Rectangle* and *Leaderboard* are all considered Banners. therefore you use the same type of ad unit for all of them and you specify the size on the app following the Admob documentation instructions.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-005.png)

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-006.png)

After this step, you will obtain an **Ad Unit Id**. Use this to request ads for this placement.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-007.png)

### Create interstitial ad unit

Create a new ad unit and set up the format as **Interstitial**

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-008.png)

After this step, you will obtain an **Ad Unit Id**. Use this to request ads for this placement.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-009.png)

### Create Rewarded ad unit

Create a new ad unit and set up the format as **Rewarded**

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-019.png)

After this step, you will obtain an **Ad Unit Id**. Use this to request ads for this placement.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-020.png)

## Set up Mediation for the app

Head over to the mediation section to set up the adapters for HyBid SDK.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-010.png)

### Create Mediation Group

Create a mediation group for each placement format you want to use *PubNative Admob adapter* in.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-011.png)

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-012.png)

### Select ad units

On the Ad units section of the mediation group, click on the *Add ad units* button to start choosing which placements you want to include this mediation group.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-013.png)

### Remove automatic eCPM (optional)

If you want to guarantee that your adapters are going to be called before the Admob network, you should remove the Real Time eCPM and set a price lower than the floor price of your adapters.

***This is not recommended since Admob Network might have higher eCPMs in some cases***

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-014.png)

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-015.png)

### Create custom event

To create the custom events for the adapters in the mediation group, head over to the *Ad Sources* section and click on the *Add Custom Event* button

Choose a name for the custom event that easily identifies that it's a PubNative adapter.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-016.png)

On the class name, enter the full name of the adapter you want to use, including the package name.

In this example we are setting up the banner adapter. You can see below the full list of adapters per ad format.

On the parameter section, you should add the JSON you can find below the list of adapters. Make sure to use the proper app token and zone id that will serve the specific ad size you will be requesting.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-017.png)

Insert for each format the following custom event names and params:

Custom event for Banner:

``` Java
net.pubnative.hybid.adapters.admob.mediation.HyBidMediationBannerCustomEvent
```

Custom event for Medium:

``` Java
net.pubnative.hybid.adapters.admob.mediation.HyBidMediationMRectCustomEvent
```

Custom event for Leaderboard:

``` Java
net.pubnative.hybid.adapters.admob.mediation.HyBidMediationLeaderboardCustomEvent
```

Custom event for Interstitial:

``` Java
net.pubnative.hybid.adapters.admob.mediation.HyBidMediationInterstitialCustomEvent
```

Custom event for Rewarded:

``` Java
net.pubnative.hybid.adapters.admob.mediation.HyBidMediationRewardedVideoCustomEvent
```

Custom event for Native:

``` Java
net.pubnative.hybid.adapters.admob.mediation.HyBidMediationNativeCustomEvent
```

Parameters to set up [Example]:

``` Json
{
    "pn_app_token": "1234567890abcdefghijklmnopqrstuv",
    "pn_zone_id": "1"
}
```

After setting up your ad sources. you should be able to see the waterfall order for the selected ad units

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-018.png)

## Request ads

Ads should be requested using the regular Admob process using the generated **Ad Unit Ids**. You can find the intructions in the Admob [developers page](https://developers.google.com/admob/android/banner).

## Initialization
**Please note**: to complete implementation, the HyBid SDK needs to be initialized. Follow the HyBid integration guide and complete [this step](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration#sdk-initialisation). 

***
**[<- MoPub Mediation](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/MoPub-Mediation)**