# TokenizedSecurityInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**underlying** | **string** | Underlying stock symbol for the stock token | [optional] [default to undefined]
**currentMultiplier** | **string** | Latest split multiplier for the stock token. This field applies only to stock tokens that have undergone a split. For example, &#x60;current_multiplier &#x3D; 2&#x60; for AAPLX means the underlying stock underwent a 2-for-1 split. Two AAPLX tokens on Gate equal two AAPL shares or one on-chain AAPLX token. | [optional] [default to undefined]
**isin** | **string** | ISIN of the underlying stock | [optional] [default to undefined]
**tokenIsin** | **string** | ISIN of the stock token | [optional] [default to undefined]

