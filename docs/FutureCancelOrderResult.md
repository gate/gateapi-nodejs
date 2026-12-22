# FutureCancelOrderResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Order ID | [optional] [default to undefined]
**userId** | **number &#124; bigint** | User ID | [optional] [default to undefined]
**succeeded** | **boolean** | Whether cancellation succeeded | [optional] [default to undefined]
**message** | **string** | Error description when cancellation fails, empty if successful | [optional] [default to undefined]
**contract** | **string** | Futures contract identifier. Returned on successful cancellation. If cancellation fails, the field is empty or omitted. | [optional] [default to undefined]

