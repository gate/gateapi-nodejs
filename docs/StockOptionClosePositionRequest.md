# StockOptionClosePositionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Option contract symbol to close, with an available position. | [default to undefined]
**quantity** | **string** | Quantity to close as a positive decimal string. Must not exceed the available position and must satisfy the contract\&#39;s minimum, maximum and quantity increment rules. | [default to undefined]
**orderType** | [**StockOptionOrderType**](StockOptionOrderType.md) |  | [optional] [default to undefined]
**price** | **string** | Positive limit closing price as a plain decimal string, up to 64 characters, without scientific notation. Ignored for market closing orders. | [optional] [default to undefined]
**clientOrderId** | **string** | Custom closing order identifier. Generated automatically when omitted or whitespace-only. | [optional] [default to undefined]

