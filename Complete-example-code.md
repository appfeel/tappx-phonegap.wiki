Note that the tappx ads are configured inside `onDeviceReady()`. This is because only after device ready the Tappx Cordova plugin will be working.

```javascript

    function initAds() {
      if (tappx) {
        var adPublisherIds = {
          ios : {
            banner : "ca-app-pub-8440343014846849/3119840614",
            interstitial : "ca-app-pub-8440343014846849/4596573817"
          },
          android : {
            banner : "ca-app-pub-8440343014846849/3119840614",
            interstitial : "ca-app-pub-8440343014846849/4596573817"
          }
        };
    	  
        var admobid = (/(android)/i.test(navigator.userAgent)) ? adPublisherIds.android : adPublisherIds.ios;
            
        tappx.setOptions({
          publisherId:      admobid.banner,
          interstitialAdId: admobid.interstitial,
          tappxIdiOs:       "/120940746/Pub-2702-iOS-8226",
          tappxIdAndroid:   "/120940746/Pub-2700-Android-8171",
          tappxShare:       0.5
        });

        registerAdEvents();
        
      } else {
        alert('Tappx plugin not ready');
      }
    }
    
    function onAdLoaded(e) {
      if (e.adType === tappx.AD_TYPE.INTERSTITIAL) {
        tappx.showInterstitialAd();
        showNextInterstitial = setTimeout(function() {
          tappx.requestInterstitialAd();
        }, 2 * 60 * 1000); // 2 minutes
      }
    }
    
    // optional, in case respond to events
    function registerAdEvents() {
      document.addEventListener(tappx.events.onAdLoaded, onAdLoaded);
      document.addEventListener(tappx.events.onAdFailedToLoad, function (e) {});
      document.addEventListener(tappx.events.onAdOpened, function (e) {});
      document.addEventListener(tappx.events.onAdClosed, function (e) {});
      document.addEventListener(tappx.events.onAdLeftApplication, function (e) {});
      document.addEventListener(tappx.events.onInAppPurchaseRequested, function (e) {});
    }
        
    function onDeviceReady() {
      document.removeEventListener('deviceready', onDeviceReady, false);
      initAds();

      // display a banner at startup
      tappx.createBannerView();
        
      // request an interstitial
      tappx.requestInterstitialAd();
    }
    
    document.addEventListener("deviceready", onDeviceReady, false);
```