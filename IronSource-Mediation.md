To use **HyBid SDK** directly in IronSource Mediation you will need to integrate the IronSource SDK and the Hybid SDK into your app.

## Integrate IronSource SDK

To integrate IronSource SDK into your app you should follow the instructions in their [website](https://developers.is.com/ironsource-mobile/android/android-sdk/).

## Integrate HyBid SDK

To integrate the HyBid SDK follow the instruction in the [integration](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration) page.

You also need to import the **Admob Adapters** module from the HyBid SDK:

``` groovy
implementation 'net.pubnative:hybid.sdk:2.11.0'
implementation 'net.pubnative:hybid.adapters.ironsource:2.11.0'
```

## Set up the placements on IronSource Dashboard

To set up the HyBid Adapters in the IronSource mediation you need to follow a few steps. 

If you already have an app and ad units created then you can skip these steps.

### Create app

Create a new app in the IronSource Dashboard

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-001.png)

Enter the basic information on the dialog.

![](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/Images/admob-mediation-003.png)

Use the **app key** you are given to initialize the IronSource SDK on the app's main activity as specified in the documentation.


## Request ads

Ads should be requested using the regular IronSource process using the generated **Placement name**. You can find the instructions in the IronSource [developers page](https://developers.is.com/ironsource-mobile/android/interstitial-mediation-integration-android/).

***
**[<- GAM Mediation](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/GAM-Mediation)**