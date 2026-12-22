# CrossexPredictionOrderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Market symbol returned by the prediction market trading rules endpoint. | [default to undefined]
**outcome** | **CrossexPredictionOrderRequest.Outcome** | Outcome. YES and NO correspond to yes_outcome and no_outcome in the trading rules, respectively. | [default to undefined]
**side** | **CrossexPredictionOrderRequest.Side** | Order side. BUY to buy or SELL to sell. | [default to undefined]
**type** | **CrossexPredictionOrderRequest.Type** | Order type. LIMIT for a limit order or MARKET for a market order. | [optional] [default to &#39;LIMIT&#39;]
**timeInForce** | **CrossexPredictionOrderRequest.TimeInForce** | Limit orders support GTC (good till canceled) and POC (post only). Market orders support IOC (immediate or cancel) and FOK (fill or kill). | [default to undefined]
**qty** | **string** | Number of shares. Required for limit orders and market sells. Must be greater than 0, at most 1,000,000, and comply with min_size and lot_size. Ignored for market buys. | [optional] [default to undefined]
**quoteQty** | **string** | USDC amount required for market buys. Must not exceed 1,000,000 and must remain positive after truncation to one decimal place. | [optional] [default to undefined]
**price** | **string** | Limit price per share. Required for limit orders. Must be greater than 0, less than 1, and a multiple of tick_size. Ignored for market orders. | [optional] [default to undefined]
**text** | **string** | Client order ID. Use only ASCII letters, digits, underscores, and hyphens. Leave blank to use the system order ID. | [optional] [default to undefined]

## Enum: CrossexPredictionOrderRequest.Outcome

* `YES` (value: `'YES'`)

* `NO` (value: `'NO'`)


## Enum: CrossexPredictionOrderRequest.Side

* `BUY` (value: `'BUY'`)

* `SELL` (value: `'SELL'`)


## Enum: CrossexPredictionOrderRequest.Type

* `LIMIT` (value: `'LIMIT'`)

* `MARKET` (value: `'MARKET'`)


## Enum: CrossexPredictionOrderRequest.TimeInForce

* `GTC` (value: `'GTC'`)

* `POC` (value: `'POC'`)

* `IOC` (value: `'IOC'`)

* `FOK` (value: `'FOK'`)


