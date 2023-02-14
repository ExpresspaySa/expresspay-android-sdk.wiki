This page describes the ExpressPay Android SDK GET_TRANS_STATUS Adapter.

## Overview

Gets order status from Payment Platform.

![](https://github.com/ExpresspaySa/expresspay-android-sdk/blob/master/media/get-trans-status.gif)

## GET_TRANS_STATUS

1. The GET_TRANS_STATUS Adapter operation method based on the cardholder data:

```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [ExpressPayGetTransactionStatusCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @NonNull
    callback: ExpressPayGetTransactionStatusCallback
)
```

2. The GET_TRANS_STATUS Adapter operation method based on the hash data:

```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [ExpressPayGetTransactionStatusCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @NonNull
    callback: ExpressPayGetTransactionStatusCallback
)
```
 
3. The `ExpressPayGetTransactionStatusCallback` results:

| Result | Description |
|-|-|
| `ExpressPayGetTransactionStatusResult.Success` | success result. |

#### [Go to GET_TRANS_DETAILS](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/GET_TRANS_DETAILS)