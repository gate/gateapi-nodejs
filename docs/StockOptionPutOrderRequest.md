# StockOptionPutOrderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Full option contract symbol to trade, obtained from the contract list or option chain. | [default to undefined]
**side** | [**StockOptionOrderSide**](StockOptionOrderSide.md) |  | [default to undefined]
**orderType** | [**StockOptionOrderType**](StockOptionOrderType.md) |  | [default to undefined]
**timeInForce** | [**StockOptionTimeInForce**](StockOptionTimeInForce.md) |  | [default to undefined]
**price** | **string** | Limit order price as a positive plain decimal string, up to 64 characters, without scientific notation. Required for limit orders and ignored for market orders. | [optional] [default to undefined]
**quantity** | **string** | Order quantity as a positive decimal string within the contract\&#39;s minimum and maximum order quantities. | [default to undefined]
**clientOrderId** | **string** | Optional custom order identifier, up to 30 UTF-8 bytes. Generated automatically when omitted or whitespace-only. | [optional] [default to undefined]

