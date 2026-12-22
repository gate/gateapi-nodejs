# InlineResponse200

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exchangeType** | **string** | Exchange | [optional] [default to undefined]
**spotMakerFee** | **string** | spotMakerfee rate | [default to undefined]
**spotTakerFee** | **string** | spotTakerfee rate | [default to undefined]
**spotRpiMakerFee** | **string** | Spot RPI order maker fee rate | [optional] [default to undefined]
**futureMakerFee** | **string** | contractMakerfee rate | [default to undefined]
**futureTakerFee** | **string** | contractTakerfee rate | [default to undefined]
**futureRpiMakerFee** | **string** | Futures RPI order maker fee rate | [optional] [default to undefined]
**specialFeeList** | [**Array<CrossexSpecialFee>**](CrossexSpecialFee.md) | Special fee rates by trading pair. - Binance TradFi futures use a zero maker fee rate and half the user\&#39;s futures taker fee rate. - Bybit TradFi futures use a zero maker fee rate. The taker fee rate is the user\&#39;s futures taker fee rate multiplied by the configured factor. - Gate TradFi futures use the applicable VIP tier and fee configuration. Market-maker fee settings affect when the maker fee rate applies. - An entry may include &#x60;rpi_fee_rate&#x60; when the user is eligible for RPI and the trading pair supports it. | [default to undefined]

