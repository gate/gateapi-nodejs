# CrossexPosition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**userId** | **string** | User ID | [optional] [default to undefined]
**positionId** | **string** | Position ID | [optional] [default to undefined]
**symbol** | **string** | Currency pair | [optional] [default to undefined]
**positionSide** | **string** | Position Direction | [optional] [default to undefined]
**initialMargin** | **string** | Initial Margin | [optional] [default to undefined]
**isolatedMargin** | **string** | Isolated margin. It is 0 in cross margin mode and applies only to isolated margin positions | [optional] [default to undefined]
**marginMode** | **string** | Margin mode (CROSS/ISOLATED) | [optional] [default to undefined]
**maintenanceMargin** | **string** | Maintenance margin | [optional] [default to undefined]
**positionQty** | **string** | Position Quantity | [optional] [default to undefined]
**positionValue** | **string** | Position Value | [optional] [default to undefined]
**upnl** | **string** | Unrealized P&amp;L | [optional] [default to undefined]
**upnlRate** | **string** | Unrealized P&amp;L Ratio | [optional] [default to undefined]
**entryPrice** | **string** | Position Average Entry Price | [optional] [default to undefined]
**liqPrice** | **string** | Liquidation price. It is 0 in cross margin mode and applies only to isolated margin positions; 0 in isolated margin mode means the position will not be liquidated | [optional] [default to undefined]
**markPrice** | **string** | Mark price | [optional] [default to undefined]
**leverage** | **string** | Position Leverage | [optional] [default to undefined]
**maxLeverage** | **string** | Maximum leverage | [optional] [default to undefined]
**riskLimit** | **string** | Position risk limit | [optional] [default to undefined]
**fee** | **string** | Position Fee | [optional] [default to undefined]
**fundingFee** | **string** | Accumulated position funding fee. A positive value indicates a gain, while a negative value indicates a loss. | [optional] [default to undefined]
**fundingTime** | **string** | Position funding fee collection time (0 indicates it has not been collected yet) | [optional] [default to undefined]
**createTime** | **string** | Position Creation Time | [optional] [default to undefined]
**updateTime** | **string** | Position Update Time | [optional] [default to undefined]
**closedPnl** | **string** | Realized PnL | [optional] [default to undefined]
**riskLimits** | [**Array<CrossexPositionRiskLimit>**](CrossexPositionRiskLimit.md) | Position-specific risk limits. An empty array indicates that no position-specific tiers apply. When tiers apply, the array contains one object with the position\&#39;s &#x60;symbol&#x60; and its &#x60;tiers&#x60;. | [optional] [default to undefined]

