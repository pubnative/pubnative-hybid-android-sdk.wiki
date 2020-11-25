Interstitials will be rendered using the HyBid SDK.

Requirements:
* Ad Zone Id from the PubNative Publisher Dashboard

## Create **HyBidInterstitialAd** attribute in you activity or fragment

``` Java
private HyBidInterstitialAd mInterstitial;
```

## Request the ad
 
Create an instance of the interstitial object using the **zone id** and setting a **listener**. Use the **load** method to make an ad request.

``` Java
private void loadInterstitial() {
    mInterstitial = new HyBidInterstitialAd(this,"ZONE_ID", new HyBidInterstitialAd.Listener() {
        @Override
        public void onInterstitialLoaded() {
                
        }

        @Override
        public void onInterstitialLoadFailed(Throwable error) {
                
        }

        @Override
        public void onInterstitialImpression() {
                
        }

        @Override
        public void onInterstitialDismissed() {
                
        }

        @Override
        public void onInterstitialClick() {
                
        }
    });
    mInterstitial.load();
}
```

## Display the ad

After the ad is successfully retrieved from the server, the **onInterstitialLoaded** callback will notify that the ad is ready to be displayed.

You can display the interstitial as soon as it's loaded using after getting the callback. Use the **show** method to display the ad:

``` Java
mInterstitial = new HyBidInterstitialAd(this,"", new HyBidInterstitialAd.Listener() {
    @Override
    public void onInterstitialLoaded() {
        mInterstitial.show();    
    }

    @Override
    public void onInterstitialLoadFailed(Throwable error) {
                
    }

    @Override
    public void onInterstitialImpression() {
                
    }

    @Override
    public void onInterstitialDismissed() {
                
    }

    @Override
    public void onInterstitialClick() {
                
    }
});
```

if you don't want to show the ad right away after being loaded, you can use the **isReady** method that returns a boolean stating if the ad has been loaded and is ready to be displayed.

``` Java
if (mInterstitial.isReady()) {
    mInterstitial.show();
}
```

Finally destroy the interstitial when the activity or fragment are destroyed

``` Java
@Override
public void onDestroy() {
    if (mInterstitial != null) {
        mInterstitial.destroy();
    }
    super.onDestroy();
}
```

## Video skip offset

The interstitial can display two kinds of ads: html and video. All video ads are considered not skippable unless the advertiser defines a position from which the ad can be skipped.

On HyBid you can set manually a minimum amount of seconds until the video ad can be skipped. If the time defined by the advertiser is higher that the one defined by the developer, then the advertiser one will be used to respect the measurement criteria.

``` Java
mInterstitial.setSkipOffset(10); //10 seconds
```

Keep in mind that this only applies to video ads.

***
**[<- Leaderboard Banners](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Leaderboard-Banners)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Native Ads](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Native)**