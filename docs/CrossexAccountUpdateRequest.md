# CrossexAccountUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**positionMode** | **string** | Futures position mode (SINGLE/DUAL) | [optional] [default to undefined]
**accountMode** | **string** | Account mode (CROSS_EXCHANGE/ISOLATED_EXCHANGE, default: CROSS_EXCHANGE) | [optional] [default to undefined]
**exchangeType** | **string** | Exchange whose futures position mode to change (&#x60;BINANCE&#x60;, &#x60;OKX&#x60;, &#x60;GATE&#x60;, &#x60;BYBIT&#x60;, &#x60;KRAKEN&#x60;, &#x60;HYPERLIQUID&#x60;, &#x60;DERIBIT&#x60;, &#x60;LIGHTER&#x60;, &#x60;ASTER&#x60;, or &#x60;CROSSEX&#x60;). This field is required for a position-mode change when the current account mode is &#x60;ISOLATED_EXCHANGE&#x60;. | [optional] [default to undefined]

