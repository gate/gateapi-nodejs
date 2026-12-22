# CrossexIsolatedMarginRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Hyperliquid futures trading pair | [default to undefined]
**margin** | **string** | Isolated margin adjustment amount. A positive value adds margin, and a negative value removes it. Values with more than two decimal places are truncated toward zero. When adding margin, the USDT equivalent of the added amount must be at most 80% of the account\&#39;s available margin. | [default to undefined]
**positionSide** | **CrossexIsolatedMarginRequest.PositionSide** | Position side. In one-way mode (&#x60;SINGLE&#x60;), omitting this field uses &#x60;NONE&#x60;. In hedge mode (&#x60;DUAL&#x60;), specify &#x60;LONG&#x60; or &#x60;SHORT&#x60;. | [optional] [default to undefined]

## Enum: CrossexIsolatedMarginRequest.PositionSide

* `NONE` (value: `'NONE'`)

* `LONG` (value: `'LONG'`)

* `SHORT` (value: `'SHORT'`)


