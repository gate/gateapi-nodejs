# CrossexAccountAsset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**userId** | **string** | User ID | [optional] [default to undefined]
**coin** | **string** | Currency | [optional] [default to undefined]
**exchangeType** | **string** | Exchange | [optional] [default to undefined]
**price** | **string** | Asset valuation price in USDT. Returns &#x60;\&quot;1\&quot;&#x60; for USDT. For other assets, returns the index price if available, or the latest price for the corresponding spot pair if no index price is available. | [optional] [default to undefined]
**balance** | **string** | Balance | [optional] [default to undefined]
**upnl** | **string** | Unrealized P&amp;L | [optional] [default to undefined]
**equity** | **string** | Net margin equity for the currency | [optional] [default to undefined]
**futuresInitialMargin** | **string** | Currency-specific futures initial margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] [default to undefined]
**futuresMaintenanceMargin** | **string** | Currency-specific futures maintenance margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] [default to undefined]
**borrowingInitialMargin** | **string** | Currency-specific margin trading initial margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | [default to undefined]
**borrowingMaintenanceMargin** | **string** | Currency-specific margin trading maintenance margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | [default to undefined]
**availableBalance** | **string** | Available Balance | [optional] [default to undefined]
**liability** | **string** | Liability for the currency. This value is populated only for USDT, USDC, or USD | [optional] [default to undefined]

