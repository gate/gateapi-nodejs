# StockOptionOrderBook

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Full option contract symbol. | [optional] [default to undefined]
**symbolDisplay** | **string** | Option contract name for display. | [optional] [default to undefined]
**bids** | [**Array<StockOptionOrderBookItem>**](StockOptionOrderBookItem.md) | Bid prices; at most one level, or an empty array when no quote is available. | [optional] [default to undefined]
**asks** | [**Array<StockOptionOrderBookItem>**](StockOptionOrderBookItem.md) | Ask prices; at most one level, or an empty array when no quote is available. | [optional] [default to undefined]

