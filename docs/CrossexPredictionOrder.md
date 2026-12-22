# CrossexPredictionOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**userId** | **number &#124; bigint** | User ID | [optional] [default to undefined]
**orderId** | **number &#124; bigint** | Order ID | [optional] [default to undefined]
**text** | **string** | User-defined Order ID | [optional] [default to undefined]
**symbol** | **string** | Market symbol | [optional] [default to undefined]
**outcome** | **string** | Outcome (YES or NO) | [optional] [default to undefined]
**side** | **string** | Order side (BUY or SELL) | [optional] [default to undefined]
**type** | **string** | Order type (LIMIT or MARKET) | [optional] [default to undefined]
**attribute** | **string** | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order) | [optional] [default to undefined]
**qty** | **string** | Number of shares ordered | [optional] [default to undefined]
**quoteQty** | **string** | Market buy amount | [optional] [default to undefined]
**price** | **string** | Order price | [optional] [default to undefined]
**executedQty** | **string** | Total shares filled | [optional] [default to undefined]
**executedAvgPrice** | **string** | Average fill price | [optional] [default to undefined]
**executedAmount** | **string** | Total value of fills | [optional] [default to undefined]
**timeInForce** | **string** | Time in force | [optional] [default to undefined]
**state** | **string** | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL) | [optional] [default to undefined]
**reason** | **string** | Reason for the order status | [optional] [default to undefined]
**lastExecutedQty** | **string** | Shares in the most recent fill | [optional] [default to undefined]
**lastExecutedPrice** | **string** | Price of the most recent fill | [optional] [default to undefined]
**lastExecutedAmount** | **string** | Value of the most recent fill | [optional] [default to undefined]
**fee** | **string** | Fee | [optional] [default to undefined]
**feeCoin** | **string** | Fee currency | [optional] [default to undefined]
**createTime** | **number &#124; bigint** | Creation time in milliseconds | [optional] [default to undefined]
**updateTime** | **number &#124; bigint** | Last update time in milliseconds | [optional] [default to undefined]

