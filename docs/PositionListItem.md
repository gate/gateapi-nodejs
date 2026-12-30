# PositionListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Symbol | [optional] [default to undefined]
**exchange** | **PositionListItem.Exchange** | Exchange. - us: US stocks. - hk: Hong Kong stocks. - kr: Korean stocks. - jp: Japanese stocks. | [optional] [default to undefined]
**quoteCurrency** | **string** | Quote currency | [optional] [default to undefined]
**quoteCurrencyPrecision** | **number** | Quote currency precision | [optional] [default to undefined]
**fxRate** | **string** | Quote currency to USD exchange rate | [optional] [default to undefined]
**tradeStatus** | **PositionListItem.TradeStatus** | Trading status. - pre_market: Pre-market. - open: Regular trading session. - post_market: Post-market. - night_market: Overnight trading session. | [optional] [default to undefined]
**symbolDesc** | **string** | Symbol description | [optional] [default to undefined]
**positionPnl** | **string** | Position P&amp;L | [optional] [default to undefined]
**todayPnl** | **string** | Today\&#39;s P&amp;L | [optional] [default to undefined]
**pnlRate** | **string** | Yield | [optional] [default to undefined]
**todaySellAmount** | **string** | Today\&#39;s sales amount | [optional] [default to undefined]
**todayBuyAmount** | **string** | Today\&#39;s purchase amount | [optional] [default to undefined]
**todaySellVolume** | **string** | Today\&#39;s sell volume | [optional] [default to undefined]
**todayBuyVolume** | **string** | Today\&#39;s buy volume | [optional] [default to undefined]
**yesterdayVolume** | **string** | Previous close position quantity | [optional] [default to undefined]
**volume** | **string** | Position quantity | [optional] [default to undefined]
**available** | **string** | Available position quantity | [optional] [default to undefined]
**transferOutPendingQty** | **string** | Stock transfer in progress quantity | [optional] [default to undefined]
**avgCostPrice** | **string** | Cost price | [optional] [default to undefined]
**dilutedCostPrice** | **string** | Diluted cost price | [optional] [default to undefined]
**lastPrice** | **string** | Latest price | [optional] [default to undefined]
**extendedLastPrice** | **string &#124; null** | Extended hours latest price | [optional] [default to undefined]
**maxOrderVolume** | **string** | Maximum order quantity | [optional] [default to undefined]
**stepOrderVolume** | **string** | Order step size | [optional] [default to undefined]
**minOrderVolume** | **string** | Minimum order quantity | [optional] [default to undefined]
**pricePrecision** | **number** | Price precision | [optional] [default to undefined]
**priceProtection** | **string** | Price protection range | [optional] [default to undefined]
**sellPriceProtection** | **string** | Sell price protection rate | [optional] [default to undefined]
**buyPriceProtection** | **string** | Buy price protection rate | [optional] [default to undefined]
**commissionRate** | **string** | Fee Rate | [optional] [default to undefined]
**slippageRate** | **string** | Slippage | [optional] [default to undefined]

## Enum: PositionListItem.Exchange

* `Us` (value: `'us'`)

* `Hk` (value: `'hk'`)

* `Kr` (value: `'kr'`)

* `Jp` (value: `'jp'`)


## Enum: PositionListItem.TradeStatus

* `PreMarket` (value: `'pre_market'`)

* `Open` (value: `'open'`)

* `PostMarket` (value: `'post_market'`)

* `NightMarket` (value: `'night_market'`)


