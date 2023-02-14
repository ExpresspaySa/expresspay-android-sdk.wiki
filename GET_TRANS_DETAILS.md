This page describes the ExpressPay Android SDK GET_TRANS_DETAILS Adapter.

## Overview

Gets all history of transactions by the order.

![](https://github.com/ExpresspaySa/expresspay-android-sdk/blob/master/media/get-trans-details.gif)

## GET_TRANS_DETAILS

1. The GET_TRANS_DETAILS Adapter operation method based on the cardholder data:

```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param payerEmail customer’s email. String up to 256 characters.
 * @param cardNumber the credit card number.
 * @param callback the [ExpressPayGetTransactionDetailsCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    payerEmail: String,
    @NonNull
    cardNumber: String,
    @NonNull
    callback: ExpressPayGetTransactionDetailsCallback
)
```

2. The GET_TRANS_DETAILS Adapter operation method based on the hash data:

```kotlin
/**
 * @param transactionId transaction ID in the Payment Platform. UUID format value.
 * @param hash special signature to validate your request to payment platform.
 * @param callback the [ExpressPayGetTransactionDetailsCallback].
 */
fun execute(
    @NonNull
    transactionId: String,
    @NonNull
    hash: String,
    @NonNull
    callback: ExpressPayGetTransactionDetailsCallback
)
```
 
3. The `ExpressPayGetTransactionDetailsCallback` results:

| Result | Description |
|-|-|
| `ExpressPayGetTransactionDetailsResult.Success` | success result. |

#### [Go to RECURRING_SALE](https://github.com/ExpresspaySa/expresspay-android-sdk/wiki/RECURRING_SALE)