# StockOptionOptionChain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**underlying** | **string** | Option underlying symbol. | [optional] [default to undefined]
**expirationDate** | **string** | Option expiration date in YYYY-MM-DD format. | [optional] [default to undefined]
**expirationDateTs** | **number &#124; bigint** | Unix timestamp of the expiration date. | [optional] [default to undefined]
**indexPrice** | **string** | Underlying index price; empty when no valid value is available. | [optional] [default to undefined]
**list** | [**Array<StockOptionOptionChainItem>**](StockOptionOptionChainItem.md) | List of query results. | [optional] [default to undefined]

