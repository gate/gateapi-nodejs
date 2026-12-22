# CrossexTrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**userId** | **string** | User ID | [optional] [default to undefined]
**transactionId** | **string** | filledrecordsID | [optional] [default to undefined]
**orderId** | **string** | Order ID | [optional] [default to undefined]
**text** | **string** | User Order ID | [optional] [default to undefined]
**symbol** | **string** | Currency pair | [optional] [default to undefined]
**exchangeType** | **string** | Trading venue. For a stock or ETF fill, returns the listing market (&#x60;US&#x60;, &#x60;HK&#x60;, &#x60;KR&#x60;, or &#x60;JP&#x60;). | [optional] [default to undefined]
**businessType** | **string** | Business type. The value is &#x60;STOCK&#x60; for a stock or &#x60;ETF&#x60; for an ETF. | [optional] [default to undefined]
**side** | **string** | Buy/Sell Direction | [optional] [default to undefined]
**qty** | **string** | Trading size | [optional] [default to undefined]
**price** | **string** | Fill price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [optional] [default to undefined]
**fxRate** | **string** | Settlement exchange rate used for this stock or ETF fill, as a decimal string. The value is the amount of USDT per unit of the listing market\&#39;s quote currency. This field may be absent from older fills. | [optional] [default to undefined]
**fee** | **string** | Fee | [optional] [default to undefined]
**feeCoin** | **string** | Fee currency | [optional] [default to undefined]
**feeRate** | **string** | Fee Rate | [optional] [default to undefined]
**matchRole** | **string** | Filled Role | [optional] [default to undefined]
**rpnl** | **string** | Realized P&amp;L | [optional] [default to undefined]
**positionMode** | **string** | Position Mode | [optional] [default to undefined]
**positionSide** | **string** | Position Direction | [optional] [default to undefined]
**createTime** | **string** | Created time | [optional] [default to undefined]

