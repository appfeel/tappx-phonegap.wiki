To install this plugin with [Cordova CLI (Command-line Interface)](http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command-line%20Interface), use one of the following command lines:

* `cordova plugin add com.ads.tappx`
* `cordova plugin add https://github.com/appfeel/tappx-phonegap.git`

If you are using the Phonegap CLI, you should use one of the following command lines:

* `phonegap local plugin add com.ads.tappx`
* `phonegap local plugin add https://github.com/appfeel/tappx-phonegap.git`

To use in [Phonegap Build](https://build.phonegap.com), place the following tag in your `config.xml` file:

```xml
<gap:plugin name="com.ads.tappx" source="plugins.cordova.io" />
```

To use with [Ionic Framework](http://ionicframework.com/), use one of the following command lines:

* `ionic plugin add com.ads.tappx`
* `ionic plugin add https://github.com/appfeel/tappx-phonegap.git`

---
With this plugin it's possible to decide how much traffic will be requested to Tappx and how much will it be requested to Tappx. To configure the amount of traffic that will be delivered to Tappx, use the [setOptions](https://github.com/appfeel/tappx-phonegap/wiki/setOptions) javascript call.

For example, to let the plugin request Tappx ads 80% of the available impression requests, specify the following options (the remaining 20% impression requests will be requested to AdMob):

```javascript
    
    function onDeviceReady() {
      document.removeEventListener('deviceready', onDeviceReady, false);
      
      // Set AdMobAds options:
      tappx.setOptions({
        publisherId:          "YOUR_ADMOB_PUBLISHER_ID",      // Required
        interstitialAdId:     "YOUR_ADMOB_INTERSTITIAL_ID",   // Optional
        tappxIdiOs:           "YOUR_TAPPX_IOS_ID",            // Optional
        tappxIdAndroid:       "YOUR_TAPPX_ANDROID_ID",        // Optional
        tappxShare:           0.8                             // Optional
      });
      
      // Start showing banners (will show atomatically as autoShowBanner is set to true by default)
      tappx.createBannerView();
      
      // Request interstitial (will present automatically as autoShowInterstitial is set to true by default)
      tappx.requestInterstitial();
    }
    
    document.addEventListener("deviceready", onDeviceReady, false);
```

Specifying `tappxShare : 1`, all traffic will be requested to Tappx. Specifying `tappxShare: 0`, all traffic will be requested to Admob. If you don't specify tappxId, no Tappx ad requests will be placed (even if you specify a tappxShare).