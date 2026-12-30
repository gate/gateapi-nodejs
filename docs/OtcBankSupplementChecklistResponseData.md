# OtcBankSupplementChecklistResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**userType** | **OtcBankSupplementChecklistResponseData.UserType** | personal&#x3D;individual; enterprise&#x3D;enterprise. | [default to undefined]
**items** | [**Array<OtcBankSupplementChecklistItem>**](OtcBankSupplementChecklistItem.md) |  | [default to undefined]
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] [default to undefined]
**isSameNameAccount** | **OtcBankSupplementChecklistResponseData.IsSameNameAccount &#124; null** | 0&#x3D;non-same-name; 1&#x3D;same-name; null&#x3D;no holder-name context. | [optional] [default to undefined]
**materialRuleVersion** | **string &#124; null** | Current material-rule version. A fallback version does not establish submission readiness. | [optional] [default to undefined]
**skipMaterialPage** | **boolean** | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false. | [optional] [default to undefined]
**materialReuse** | [**OtcBankMaterialReuse**](OtcBankMaterialReuse.md) |  | [optional] [default to undefined]
**agreement** | [**OtcBankAgreement**](OtcBankAgreement.md) |  | [optional] [default to undefined]
**readiness** | [**OtcBankReadiness**](OtcBankReadiness.md) |  | [optional] [default to undefined]
**pendingDependencies** | **Array<string>** | Pending dependencies. items&#x3D;[] does not mean that no materials are required. | [optional] [default to undefined]
**kycPendingItems** | **Array<string>** | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness. | [optional] [default to undefined]
**bank** | [**OtcBankComplianceDetail**](OtcBankComplianceDetail.md) |  | [optional] [default to undefined]
**errorKey** | **string** | Business error identifier. | [optional] [default to undefined]
**messageKey** | **string** | Translation key. | [optional] [default to undefined]
**messageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] [default to undefined]
**limit** | **number** | Effective limit. | [optional] [default to undefined]
**addBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] [default to undefined]
**errors** | **{ [key: string]: string; }** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] [default to undefined]
**currentBankId** | **string** | Bank ID as a decimal string. | [optional] [default to undefined]
**supplementType** | **OtcBankSupplementChecklistResponseData.SupplementType** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] [default to undefined]

## Enum: OtcBankSupplementChecklistResponseData.UserType

* `Personal` (value: `'personal'`)

* `Enterprise` (value: `'enterprise'`)


## Enum: OtcBankSupplementChecklistResponseData.IsSameNameAccount

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


## Enum: OtcBankSupplementChecklistResponseData.SupplementType

* `MaterialSupplement` (value: `'material_supplement'`)

* `ComplianceSupplement` (value: `'compliance_supplement'`)


