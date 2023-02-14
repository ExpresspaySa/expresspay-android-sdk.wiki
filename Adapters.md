This page describes the ExpressPay Android SDK adapters.

## Adapters

Adapter maps the raw Payment Platform API Action to the native Android SDK method.

All of the adapters listed in the ExpressPaySDK class as the inner object.

For example, to acquire the SALE adapter, call the following function:

```kotlin
ExpressPaySDK.Adapter.SALE
```

The acquiring of each Adapter will check the ExpressPaySDK initialization status.

The `ExpressPaySdkIsNotInitializedException` will be thrown in case of failed initialization.

This is the list of all possible ExpressPay Android SDK Adapters:

| Adapter | Description |
|-|-|
| [`ExpressPaySDK.Adapter.SALE`](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/SALE) | Creates SALE or AUTH transaction |
| [`ExpressPaySDK.Adapter.CAPTURE`](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/CAPTURE) | Creates CAPTURE transaction |
| [`ExpressPaySDK.Adapter.CREDITVOID`](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/CREDITVOID) | Creates REVERSAL or REFUND transaction |
| [`ExpressPaySDK.Adapter.GET_TRANS_STATUS`](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/GET_TRANS_STATUS) | Gets status of the transaction in Payment Platform |
| [`ExpressPaySDK.Adapter.GET_TRANS_DETAILS`](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/GET_TRANS_DETAILS) | Gets details of the order from Payment platform |
| [`ExpressPaySDK.Adapter.RECURRING_SALE`](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/RECURRING_SALE) | Creates SALE or AUTH transaction using previously used cardholder data |

#### [Go to Models](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/Models)