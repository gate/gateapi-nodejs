# CrossexAccountUpdateResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**positionMode** | **string** | Requested futures position mode to modify (SINGLE/DUAL) | [optional] [default to undefined]
**accountMode** | **string** | Requested account mode to modify (CROSS_EXCHANGE/ISOLATED_EXCHANGE, default: CROSS_EXCHANGE) | [optional] [default to undefined]
**exchangeType** | **string** | Exchange specified in the update request (&#x60;BINANCE&#x60;, &#x60;OKX&#x60;, &#x60;GATE&#x60;, &#x60;BYBIT&#x60;, &#x60;KRAKEN&#x60;, &#x60;HYPERLIQUID&#x60;, &#x60;DERIBIT&#x60;, &#x60;LIGHTER&#x60;, &#x60;ASTER&#x60;, or &#x60;CROSSEX&#x60;). The request must specify this exchange when changing the futures position mode of an account in &#x60;ISOLATED_EXCHANGE&#x60; mode. | [optional] [default to undefined]

