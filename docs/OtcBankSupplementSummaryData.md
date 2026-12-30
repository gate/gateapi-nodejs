# OtcBankSupplementSummaryData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hasPending** | **boolean** | Whether supplementation currently requires user action. | [optional] [default to undefined]
**count** | **number** | Number requiring user action. | [optional] [default to undefined]
**pendingCount** | **number** | Compatibility pending count from the same source as count. | [optional] [default to undefined]
**deadlineAt** | **Date &#124; null** | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] [default to undefined]
**updateUrl** | **string &#124; null** | Bank management or supplementation entry; may be empty if not configured. | [optional] [default to undefined]
**errorKey** | **string** | Business error identifier. | [optional] [default to undefined]
**messageKey** | **string** | Translation key. | [optional] [default to undefined]
**messageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] [default to undefined]
**limit** | **number** | Effective limit. | [optional] [default to undefined]
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] [default to undefined]
**addBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] [default to undefined]
**errors** | **{ [key: string]: string; }** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] [default to undefined]
**pendingDependencies** | **Array<string>** | Dependencies that are not ready. | [optional] [default to undefined]
**currentBankId** | **string** | Bank ID as a decimal string. | [optional] [default to undefined]

