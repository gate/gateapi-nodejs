# StockOptionOrderDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orderId** | **string** | Order ID. | [optional] [default to undefined]
**symbol** | **string** | Full option contract symbol. | [optional] [default to undefined]
**symbolDisplay** | **string** | Option contract name for display. | [optional] [default to undefined]
**underlying** | **string** | Option underlying symbol. | [optional] [default to undefined]
**side** | [**StockOptionOrderSide**](StockOptionOrderSide.md) |  | [optional] [default to undefined]
**orderType** | [**StockOptionOrderType**](StockOptionOrderType.md) |  | [optional] [default to undefined]
**status** | **number** | Order status in order details. The details endpoint does not filter by status. - 1: New, validated and awaiting processing. - 2: Partially filled, with a remaining unfilled quantity. - 3: Filled, terminal. - 4: Cancelled, terminal; the order may have been partially filled. - 5: Rejected, terminal. Current orders include only 1 and 2; order history includes only 3, 4 and 5. | [optional] [default to undefined]
**statusDesc** | **string** | Human-readable order status description in the requested language. | [optional] [default to undefined]
**timeInForce** | [**StockOptionTimeInForce**](StockOptionTimeInForce.md) |  | [optional] [default to undefined]
**quantity** | **string** | Order quantity. | [optional] [default to undefined]
**filledQuantity** | **string** | Filled quantity. | [optional] [default to undefined]
**price** | **string** | Order price. | [optional] [default to undefined]
**timeSetup** | **number &#124; bigint** | Order creation time. | [optional] [default to undefined]
**avgFillPrice** | **string** | Average fill price. | [optional] [default to undefined]
**fee** | **string** | Trading fee. | [optional] [default to undefined]
**timeDone** | **number &#124; bigint** | Order completion time. | [optional] [default to undefined]

