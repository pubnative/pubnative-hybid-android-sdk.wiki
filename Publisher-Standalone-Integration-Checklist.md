All the following points must have been checked out to confirm a successful integration:

## SDK integration and initialisation
- [ ] Add [gradle dependencies](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration#install-using-gradle) for HyBid SDK.
- [ ] Add mandatory [manifest permissions](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration#manifest-permissions).
- [ ] Add Proguard configuration. [Documentation](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration#proguard).
- [ ] [Initialise the SDK](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration#sdk-initialisation) and make sure it finishes before making any ad requests.
- [ ] Use the app token provided for the Android integration. Note that an Android token won't work on iOS.
- [ ] Disable [test mode](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration#test-mode) once the app will go to production.

## Targeting (has an impact on fill rate and bid prices)
- [ ] Enable the [COPPA flag](https://github.com/pubnative/pubnative-hybid-android-sdk/wiki/HyBid-Configuration#enable-coppa-compliance) only if the app is intended for children.
- [ ] Check the state of the GDPR or CCPA consent on your app. If you have any 3rd party IAB compliant Consent Management Platform (CMP), our SDK will pick up on the state of the consent string, therefore some data could be anonymised.

## Integration troubleshooting
- [ ] No ad views, interstitial or rewarded ads are created before the HyBid SDK has finished initialising.
- [ ] No ad requests are made before the HyBid SDK has finished initialising.
- [ ] Use different [log levels](https://github.com/pubnative/pubnative-hybid-android-sdk/blob/main/hybid.demo/src/main/java/net/pubnative/lite/demo/HyBidDemoApplication.java#L86) on the app to see any error messages in the Android Studio Logcat.
- [ ] Check on Android Studio Profiler or Charles Proxy that the SDK requests are going out without errors. The url looks like **api.pubnative.net**.