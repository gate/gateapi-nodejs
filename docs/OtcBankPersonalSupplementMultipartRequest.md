# OtcBankPersonalSupplementMultipartRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankId** | **string** |  | [default to undefined]
**idDocumentFront** | **string** | ID document front-side file content (multipart file field, binary/Base64) | [optional] [default to undefined]
**idDocumentBack** | **string** | ID document back-side file content (multipart file field, binary/Base64) | [optional] [default to undefined]
**addressProof** | **string** | Proof-of-address file content (multipart file field, binary/Base64) | [optional] [default to undefined]
**relationshipProof** | **string** | Optional. JSON string of relationship_proof. | [optional] [default to undefined]
**supplementType** | **OtcBankPersonalSupplementMultipartRequest.SupplementType** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] [default to undefined]
**requestId** | **string** | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] [default to undefined]
**materialSchemaVersion** | **OtcBankPersonalSupplementMultipartRequest.MaterialSchemaVersion** | 2&#x3D;categorized material schema. | [optional] [default to undefined]
**bindingReason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] [default to undefined]
**withdrawalRelationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] [default to undefined]
**agreementVersion** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] [default to undefined]
**agreementAccepted** | **boolean** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] [default to undefined]
**bankMaterials** | **string** | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] [default to undefined]

## Enum: OtcBankPersonalSupplementMultipartRequest.SupplementType

* `MaterialSupplement` (value: `'material_supplement'`)

* `ComplianceSupplement` (value: `'compliance_supplement'`)


## Enum: OtcBankPersonalSupplementMultipartRequest.MaterialSchemaVersion

* `NUMBER_2` (value: `2`)


