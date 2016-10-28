Welcome to Tappx Phonegap plugin. This plugin allows you to **monetize** your Cordova, Phonegap, Intel XDK or Ionic apps with Tappx and AdMob ads. [Tappx](http://www.tappx.com/?h=dec334d63287772de859bdb4e977fce6) is a **FREE** ad exchange community that enables you to exchange ads between community apps.

Wiki table of contents:

* [Table of contents](https://github.com/appfeel/tappx-phonegap/wiki/Table-of-contents)
* [Change Log](https://github.com/appfeel/tappx-phonegap/wiki/Change-Log)
* [Testimonials](https://github.com/appfeel/tappx-phonegap/wiki/Testimonials)
* [Setup](https://github.com/appfeel/tappx-phonegap/wiki/Setup)
* [Angular.js, Ionic apps](https://github.com/appfeel/tappx-phonegap/wiki/Angular.js,-Ionic-apps)
* [Javascript API](https://github.com/appfeel/tappx-phonegap/wiki/Javascript-API)
  * [setOptions](https://github.com/appfeel/tappx-phonegap/wiki/setOptions)
  * Banners
    * [createBannerView](https://github.com/appfeel/tappx-phonegap/wiki/createBannerView)
    * [showBannerAd](https://github.com/appfeel/tappx-phonegap/wiki/showBannerAd)
    * [destroyBannerView](https://github.com/appfeel/tappx-phonegap/wiki/destroyBannerView)
  * Interstitials
    * [requestInterstitialAd](https://github.com/appfeel/tappx-phonegap/wiki/requestInterstitialAd)
    * [showInterstitialAd](https://github.com/appfeel/tappx-phonegap/wiki/showInterstitialAd)
  * In app purchase
    * [recordResolution](https://github.com/appfeel/tappx-phonegap/wiki/recordResolution)
    * [recordPlayBillingResolution](https://github.com/appfeel/tappx-phonegap/wiki/recordPlayBillingResolution)
  * [Events](https://github.com/appfeel/tappx-phonegap/wiki/Events)
    * [onAdLoaded] (https://github.com/appfeel/tappx-phonegap/wiki/Events#admobeventsonadloaded)
    * [onAdFailedToLoad](https://github.com/appfeel/tappx-phonegap/wiki/Events#admobeventsonadfailedtoload)
    * [onAdOpened](https://github.com/appfeel/tappx-phonegap/wiki/Events#admobeventsonadopened)
    * [onAdClosed](https://github.com/appfeel/tappx-phonegap/wiki/Events#admobeventsonadclosed)
    * [onAdLeftApplication](https://github.com/appfeel/tappx-phonegap/wiki/Events#admobeventsonadleftapplication)
    * [onInAppPurchaseRequested](https://github.com/appfeel/tappx-phonegap/wiki/Events#admobeventsoninapppurchaserequested)
* [Complete example code](https://github.com/appfeel/tappx-phonegap/wiki/Complete-example-code)
* [Contributing](https://github.com/appfeel/tappx-phonegap/wiki/Contributing)

With this plugin you can show Tappx ads as easy as:

```javascript
    tappx.createBannerView({
      publisherId:    "NONE",
      tappxIdiOS:     "/XXXXXXXXX/Pub-XXXX-iOS-IIII",
      tappxIdAndroid: "/XXXXXXXXX/Pub-XXXX-Android-AAAA",
      tappxShare:     1
    });
````

Or if you don't want the interstitial to be shown inmediately (you can show it via `onAdLoaded` callback)

    tappx.createBannerView({
      publisherId:    "NONE",
      tappxIdiOS:     "/XXXXXXXXX/Pub-XXXX-iOS-IIII",
      tappxIdAndroid: "/XXXXXXXXX/Pub-XXXX-Android-AAAA",
      tappxShare:     1,
      autoShowInterstitial: false
    });

---
## Platform SDK supported ##

* iOS, using AdMob SDK for iOS, v7.13.1
* Android, using latest Google Play Service for Android (via gradle)

---
## Demo projects: ##
- [Intel XDK](https://github.com/appfeel/admob-google-xdk)
- [Cordova/PhoneGap CLI](https://github.com/appfeel/admob-google-demo)
- [PhoneGap Build](https://github.com/appfeel/admob-phonegap-build-demo)

---
You can support this project by sharing 2% Ad traffic (it's not mandatory: if you are unwilling to share, please fork and remove the donation code).

Love the project? Wanna buy me a coffee (or a beer :D)? [Click here](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ELWJTK68B9A54&item_name=AppFeel+admob+for+cordova&item_number=com%2eadmob%2egoogle)