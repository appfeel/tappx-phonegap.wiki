Show banner ads. You must call [createBannerView](https://github.com/appfeel/tappx-phonegap/wiki/createBannerView) first, otherwise it will result in failure callback and no ads will be shown.

*Note:* It is not necessary to call this method if `autoShowBanner` was set to true when calling [setOptions](https://github.com/appfeel/tappx-phonegap/wiki/setOptions) or [createBannerView](https://github.com/appfeel/tappx-phonegap/wiki/createBannerView) (if you didn't specified `autoShowBanner`, it is true by default).

```javascript
tappx.showBannerAd(show, success, fail); 
```

* show[boolean]: Indicates whether to show or hide banner ads.
* success: success callback.
* failure: failure callback.