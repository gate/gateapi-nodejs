# OtcBankRequirementsData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**userType** | **OtcBankRequirementsData.UserType** | personal&#x3D;individual; enterprise&#x3D;enterprise. | [optional] [default to undefined]
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] [default to undefined]
**items** | [**Array<OtcBankMaterialRequirement>**](OtcBankMaterialRequirement.md) |  | [optional] [default to undefined]
**isSameNameAccount** | **OtcBankRequirementsData.IsSameNameAccount &#124; null** | 0&#x3D;non-same-name; 1&#x3D;same-name; null&#x3D;no holder-name context. | [optional] [default to undefined]
**materialRuleVersion** | **string &#124; null** | Current material-rule version. A fallback version does not establish submission readiness. | [optional] [default to undefined]
**skipMaterialPage** | **boolean** | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false. | [optional] [default to undefined]
**materialReuse** | [**OtcBankMaterialReuse**](OtcBankMaterialReuse.md) |  | [optional] [default to undefined]
**agreement** | [**OtcBankAgreement**](OtcBankAgreement.md) |  | [optional] [default to undefined]
**readiness** | [**OtcBankReadiness**](OtcBankReadiness.md) |  | [optional] [default to undefined]
**pendingDependencies** | **Array<string>** | BANK_ACCOUNT_NAME_CONTEXT_REQUIRED &#x3D; account name required, NON_SAME_NAME_PERSONAL_NOT_SUPPORTED &#x3D; personal accounts must match the verified name, BANK_AGREEMENT_CONTENT_PENDING &#x3D; non-placeholder agreement unavailable. | [optional] [default to undefined]
**kycPendingItems** | **Array<string>** | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness. | [optional] [default to undefined]
**bank** | [**OtcBankComplianceDetail**](OtcBankComplianceDetail.md) |  | [optional] [default to undefined]
**errorKey** | **string** | Business error identifier. | [optional] [default to undefined]
**messageKey** | **string** | Translation key. | [optional] [default to undefined]
**messageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] [default to undefined]
**limit** | **number** | Effective limit. | [optional] [default to undefined]
**addBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] [default to undefined]
**errors** | **{ [key: string]: string; }** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] [default to undefined]
**currentBankId** | **string** | Bank ID as a decimal string. | [optional] [default to undefined]

## Enum: OtcBankRequirementsData.UserType

* `Personal` (value: `'personal'`)

* `Enterprise` (value: `'enterprise'`)


## Enum: OtcBankRequirementsData.IsSameNameAccount

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


