# OtcStableCoinOrderDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number &#124; bigint** | Order ID | [default to undefined]
**uid** | **number &#124; bigint** | User ID | [optional] [default to undefined]
**tradeNo** | **string** | Transaction reference number | [default to undefined]
**source** | **string** | Order Origin | [optional] [default to undefined]
**payCoin** | **string** | Payment currency | [default to undefined]
**getCoin** | **string** | Received currency | [default to undefined]
**payAmount** | **string** | Payment amount as a string scaled by 10^8 | [default to undefined]
**getAmount** | **string** | Receive amount as a string scaled by 10^8 | [default to undefined]
**actualGetAmount** | **string &#124; null** | Actual amount delivered as a string scaled by 10^8. May be null before delivery. | [optional] [default to undefined]
**rate** | **string** | Exchange rate as a string scaled by 10^8. The rate is pay_amount / get_amount. | [default to undefined]
**status** | **OtcStableCoinOrderDetail.Status** | Order display status: PROCESSING (in progress), DONE (completed), or FAILED (failed) | [default to undefined]
**transferStatus** | **string &#124; null** | Raw transfer status, such as DONE or TRANSFER_REFUND | [optional] [default to undefined]
**clientOrderId** | **string &#124; null** | Conversion order ID | [optional] [default to undefined]
**paidTime** | **string &#124; null** | User payment time in YYYY-MM-DD HH:mm:ss format. May be null before payment. | [optional] [default to undefined]
**createTime** | **string** | Creation time in YYYY-MM-DD HH:mm:ss format | [default to undefined]
**updateTime** | **string &#124; null** | Last update time in YYYY-MM-DD HH:mm:ss format. May be null. | [optional] [default to undefined]
**orderType** | **OtcStableCoinOrderDetail.OrderType** | Order type. Always the string 1 for online orders. | [default to undefined]
**orderTypeText** | **OtcStableCoinOrderDetail.OrderTypeText** | Order type label. Always Online for online orders. | [default to undefined]
**merchantOrderId** | **string** | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted. | [optional] [default to undefined]

## Enum: OtcStableCoinOrderDetail.Status

* `PROCESSING` (value: `'PROCESSING'`)

* `DONE` (value: `'DONE'`)

* `FAILED` (value: `'FAILED'`)


## Enum: OtcStableCoinOrderDetail.OrderType

* `_1` (value: `'1'`)


## Enum: OtcStableCoinOrderDetail.OrderTypeText

* `Online` (value: `'Online'`)


