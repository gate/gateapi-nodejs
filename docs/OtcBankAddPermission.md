# OtcBankAddPermission

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**canAddBank** | **boolean** | Whether adding a bank is allowed; this does not approve materials or other admission checks. | [optional] [default to undefined]
**blockReason** | **OtcBankAddPermission.BlockReason &#124; null** | BANK_LIMIT_TOTAL_REACHED&#x3D;cumulative limit; BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent limit; null&#x3D;no quota block. | [optional] [default to undefined]
**messageKey** | **string &#124; null** | account_bank_limit&#x3D;cumulative-limit translation key; account_bank_concurrent&#x3D;concurrent-limit translation key; null when not blocked. | [optional] [default to undefined]
**messageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] [default to undefined]

## Enum: OtcBankAddPermission.BlockReason

* `TOTALREACHED` (value: `'BANK_LIMIT_TOTAL_REACHED'`)

* `ACTIVEREACHED` (value: `'BANK_LIMIT_ACTIVE_REACHED'`)


