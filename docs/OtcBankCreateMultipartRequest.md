# OtcBankCreateMultipartRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankAccountName** | **string** | Bank account holder name in plain UTF-8. | [default to undefined]
**bankName** | **string** |  | [default to undefined]
**bankCountry** | **string** |  | [default to undefined]
**bankAddress** | **string** |  | [default to undefined]
**iban** | **string** |  | [default to undefined]
**swift** | **string** |  | [default to undefined]
**remittanceLineNumber** | **string** |  | [optional] [default to undefined]
**agentBankName** | **string** |  | [optional] [default to undefined]
**agentBankSwift** | **string** |  | [optional] [default to undefined]
**documentationFile** | **string** | Multipart direct upload; mutually exclusive with documentation_file_key | [optional] [default to undefined]
**documentationFileKey** | **string** | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional] [default to undefined]
**fileType** | **string** | Required when using documentation_file_key; plaintext MIME or its base64 | [optional] [default to undefined]
**requestId** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] [default to undefined]
**materialSchemaVersion** | **OtcBankCreateMultipartRequest.MaterialSchemaVersion** | 2&#x3D;categorized material schema. | [optional] [default to undefined]
**bankMaterials** | **string** | JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional] [default to undefined]
**bindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] [default to undefined]
**withdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] [default to undefined]
**agreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] [default to undefined]
**agreementAccepted** | **boolean** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] [default to undefined]

## Enum: OtcBankCreateMultipartRequest.MaterialSchemaVersion

* `NUMBER_2` (value: `2`)


