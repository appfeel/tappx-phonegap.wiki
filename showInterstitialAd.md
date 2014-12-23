Show an interstitial ad.  

If this method is called before [requestInterstitialAd](https://github.com/appfeel/tappx-phonegap/wiki/requestInterstitialAd), failure callback will be called.
This method must be called when `tappx.events.onAdLoaded` event is raised. If there is no ad available it calls fail callback.

```javascript
tappx.showInterstitialAd(success, fail);
```

* success: success callback.
* failure: failure callback.