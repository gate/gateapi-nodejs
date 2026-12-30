# OtcBankResubmitRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankId** | **string** | Rejected record ID; use the rejected child application ID for a rejected supplement. | [default to undefined]
**reviewVersion** | **number &#124; bigint** | Latest version of the rejected application for resubmission; do not increment it locally. | [default to undefined]
**bankAccountName** | **string** | Bank account holder name in plain UTF-8. | [optional] [default to undefined]
**bankName** | **string** | Bank name | [optional] [default to undefined]
**bankCountry** | **string** | Bank country or region identifier. | [optional] [default to undefined]
**bankAddress** | **string** | Bank address | [optional] [default to undefined]
**iban** | **string** | Full account number or IBAN, at least 8 characters; masked values are rejected. | [optional] [default to undefined]
**swift** | **string** | Bank SWIFT/BIC. | [optional] [default to undefined]
**remittanceLineNumber** | **string &#124; null** | Routing number; may be empty. | [optional] [default to undefined]
**agentBankName** | **string &#124; null** | Intermediary bank name; may be empty. | [optional] [default to undefined]
**agentBankSwift** | **string &#124; null** | Intermediary bank SWIFT; may be empty. | [optional] [default to undefined]
**requestId** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [default to undefined]
**materialSchemaVersion** | **OtcBankResubmitRequest.MaterialSchemaVersion** | 2&#x3D;categorized material schema. | [optional] [default to undefined]
**bankMaterials** | [**OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] [default to undefined]
**bindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] [default to undefined]
**withdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] [default to undefined]
**agreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] [default to undefined]
**agreementAccepted** | **boolean** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] [default to undefined]

## Enum: OtcBankResubmitRequest.MaterialSchemaVersion

* `NUMBER_2` (value: `2`)


