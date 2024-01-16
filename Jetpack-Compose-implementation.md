### Banner
In order to use Banners, we propose creating a composable for the adView, like in the following example:
```
@Composable
fun AdView(bannerViewModel: BannerViewModel?, adSize: AdSize) {
    val context = LocalContext.current
    bannerViewModel?.createBannerAd(context, adSize)
    if (bannerViewModel?.getAdView() != null) {
        AndroidView(factory = { bannerViewModel.getAdView()!! })
    }
}
```
Inside the desired screen, the banner should be loaded, passing the intended ZoneId:
`bannerViewModel?.loadBannerAd("2")`
(IMPORTANT: Please make sure the ZoneId is the intended one for the AdSize of the placement)

Inside the view model, the banner is held in a variable:
`private var banner: HyBidAdView? = null`

and it is initiated with:

`fun createBannerAd(context: Context, adSize: AdSize) {
        banner = HyBidAdView(context, adSize)
    }`

Then, the view itself is passed using the getAdView() function, as it can be seen in this example:
`fun getAdView() : HyBidAdView? {
        return banner
    }`

The following listeners should be added to the view model:
- HyBidAdView.Listener
- VideoListener (for MRect Video ads)

A working sample can be found at https://github.com/pubnative/hybid-compose