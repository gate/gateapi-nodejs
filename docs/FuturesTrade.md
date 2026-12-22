# FuturesTrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number &#124; bigint** | Fill ID | [optional] [default to undefined]
**createTime** | **number** | Fill Time | [optional] [default to undefined]
**createTimeMs** | **number** | Trade time, with millisecond precision to 3 decimal places | [optional] [default to undefined]
**createTimeUs** | **number &#124; bigint** | Trade time as a Unix timestamp in microseconds. Returned only when the &#x60;timeUnit&#x60; request header is &#x60;microsecond&#x60;; otherwise omitted | [optional] [default to undefined]
**contract** | **string** | Futures contract | [optional] [default to undefined]
**size** | **string** | Trading size | [optional] [default to undefined]
**price** | **string** | Trade price (quote currency) | [optional] [default to undefined]
**isInternal** | **boolean** | Deprecated | [optional] [default to undefined]

