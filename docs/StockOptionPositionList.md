# StockOptionPositionList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**todayPnl** | **string** | Total daily option PnL &#x3D; sum of today_pnl for current positions + daily PnL for contracts fully closed today. The valuation price for current positions is selected by the request parameter &#x60;price_type&#x60;. | [optional] [default to undefined]
**list** | [**Array<StockOptionPositionListItem>**](StockOptionPositionListItem.md) | List of query results. | [optional] [default to undefined]

