Records the purchase status and conversion events for a play billing purchase.

```javascript
tappx.recordPlayBillingResolution(purchaseId, billingResponseCode, success, fail);
```

* purchaseId: The id of the purchase (you will get it when `tappx.events.onInAppPurchase` event is called).
* billingResponseCode: The result of a play billing purchase. The value can be any billing response code from:
  * tappx.PURCHASE_RESOLUTION.RESOLUTION_CANCELED: A resolution indicating the purchase was canceled.
  * tappx.PURCHASE_RESOLUTION.RESOLUTION_FAILURE: A resolution indicating the purchase failed.
  * tappx.PURCHASE_RESOLUTION.RESOLUTION_INVALID_PRODUCT: A resolution indicating the product is invalid.
  * tappx.PURCHASE_RESOLUTION.RESOLUTION_SUCCESS: A resolution indicating the purchase was successful.
* success: success callback.
* failure: failure callback.