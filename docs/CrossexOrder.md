# CrossexOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**userId** | **string** | User ID | [default to undefined]
**orderId** | **string** | Order ID | [default to undefined]
**text** | **string** | Client-defined order ID. | [default to undefined]
**state** | **string** | Order status: &#x60;NEW&#x60;: validated locally, pending submission to the exchange &#x60;OPEN&#x60;: resting on the exchange order book &#x60;PARTIALLY_FILLED&#x60;: partially filled &#x60;FILLED&#x60;: fully filled &#x60;FAIL&#x60;: CrossEx validation failed; see &#x60;reason&#x60; &#x60;REJECT&#x60;: rejected by the exchange; see &#x60;reason&#x60; &#x60;CANCELLED&#x60;: cancelled | [default to undefined]
**symbol** | **string** | Unique trading pair identifiers, e.g. &#x60;BINANCE_SPOT_BTC_USDT&#x60;, &#x60;BINANCE_FUTURE_BTC_USDT&#x60;. | [default to undefined]
**side** | **string** | Side (&#x60;BUY&#x60; buy / &#x60;SELL&#x60; sell). | [default to undefined]
**type** | **string** | Order type (&#x60;LIMIT&#x60; limit / &#x60;MARKET&#x60; market). | [default to undefined]
**attribute** | **string** | Order attribute (&#x60;COMMON&#x60;: regular order, &#x60;LIQ&#x60;: liquidation takeover order, &#x60;REDUCE&#x60;: position reduction during liquidation, &#x60;ADL&#x60;: auto-deleveraging order, &#x60;SETTLEMENT&#x60;: delisting settlement order, &#x60;REBASE&#x60;: system-generated rebase order).  When a contract rebase converts a position, the system creates one order that closes the original position and one that opens the adjusted position. Both orders have status &#x60;FILLED&#x60; and attribute &#x60;REBASE&#x60;.  If the venue\&#39;s rules only allow the original position to be closed, CrossEx does not open a replacement position automatically. The closing order has status &#x60;FILLED&#x60; and attribute &#x60;SETTLEMENT&#x60;. | [default to undefined]
**exchangeType** | **string** | Trading venue (&#x60;BINANCE&#x60;, &#x60;OKX&#x60;, &#x60;GATE&#x60;, &#x60;BYBIT&#x60;, &#x60;KRAKEN&#x60;, &#x60;HYPERLIQUID&#x60;, &#x60;DERIBIT&#x60;, &#x60;LIGHTER&#x60;, or &#x60;ASTER&#x60;). For stocks and ETFs, returns the listing market (&#x60;US&#x60;, &#x60;HK&#x60;, &#x60;KR&#x60;, or &#x60;JP&#x60;). | [default to undefined]
**businessType** | **string** | Business type (SPOT: spot / FUTURE: futures / MARGIN: margin / CONVERT: flash swap / STOCK: stocks / ETF: exchange-traded funds) | [default to undefined]
**qty** | **string** | Order quantity in the base currency. | [default to undefined]
**quoteQty** | **string** | Order quantity in the quote currency. | [default to undefined]
**price** | **string** | Order price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [default to undefined]
**timeInForce** | **string** | Time-in-force policy (default: GTC; allowed values: GTC, IOC, FOK, POC, and RPI) | [default to undefined]
**executedQty** | **string** | Filled base amount. | [default to undefined]
**executedAmount** | **string** | Filled amount in the quote currency. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [default to undefined]
**executedAvgPrice** | **string** | Average fill price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [default to undefined]
**feeCoin** | **string** | Fee currency | [default to undefined]
**fee** | **string** | Fee amount. | [default to undefined]
**reduceOnly** | **string** | Reduce-only order (&#x60;\&quot;true\&quot;&#x60; or &#x60;\&quot;false\&quot;&#x60;). | [default to undefined]
**leverage** | **string** | Order leverage multiplier. | [default to undefined]
**reason** | **string** | Reason for an order failure or cancellation. A system-generated &#x60;REBASE&#x60; order uses this field for the position adjustment ratio, such as &#x60;POSITION_REBASE_RATIO&#x3D;10&#x60;. | [default to undefined]
**lastExecutedQty** | **string** | Base quantity of the latest fill. | [default to undefined]
**lastExecutedPrice** | **string** | Price of the latest fill. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [default to undefined]
**lastExecutedAmount** | **string** | Amount of the latest fill. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [default to undefined]
**positionSide** | **string** | Position side (&#x60;NONE&#x60; one-way position / &#x60;LONG&#x60; long / &#x60;SHORT&#x60; short) | [default to undefined]
**createTime** | **string** | Created time | [default to undefined]
**updateTime** | **string** | Update time | [default to undefined]

