# OtcBankSupplementRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**originalBankId** | **string** | Current original bank ID, not the rejected application ID. | [default to undefined]
**requestId** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [default to undefined]
**materialSchemaVersion** | **OtcBankSupplementRequest.MaterialSchemaVersion** | 2&#x3D;categorized material schema. | [optional] [default to undefined]
**bankMaterials** | [**OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] [default to undefined]
**bindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] [default to undefined]
**withdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] [default to undefined]
**agreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] [default to undefined]
**agreementAccepted** | **boolean** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] [default to undefined]

## Enum: OtcBankSupplementRequest.MaterialSchemaVersion

* `NUMBER_2` (value: `2`)


