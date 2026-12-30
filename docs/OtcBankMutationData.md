# OtcBankMutationData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankId** | **string** | Bank ID as a decimal string. | [optional] [default to undefined]
**originalBankId** | **string &#124; null** | Bank ID as a decimal string. | [optional] [default to undefined]
**currentBankId** | **string** | Bank ID as a decimal string. | [optional] [default to undefined]
**previousBankId** | **string** | Previous record replaced by an ordinary rejected-bank resubmission. | [optional] [default to undefined]
**status** | **OtcBankMutationData.Status** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] [default to undefined]
**submissionVersion** | **number** | Server-side submission round. | [optional] [default to undefined]
**supplementStatus** | **OtcBankMutationData.SupplementStatus** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] [default to undefined]
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] [default to undefined]
**activationPending** | **boolean** | Whether both reviews passed but quota activation is pending. | [optional] [default to undefined]
**activationBlockReason** | **string &#124; null** | BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent capacity is exhausted; null when not blocked. | [optional] [default to undefined]
**defaultBankId** | **string &#124; null** | Default bank ID after the operation; null if absent. | [optional] [default to undefined]
**hasDefaultBank** | **boolean** | Whether a default bank exists after the operation. | [optional] [default to undefined]
**deleteTarget** | **OtcBankMutationData.DeleteTarget** | current_bank&#x3D;current bank; application&#x3D;supplement application; replaced_alias&#x3D;replaced old bank. | [optional] [default to undefined]
**errorKey** | **string** | Business error identifier. | [optional] [default to undefined]
**messageKey** | **string** | Translation key. | [optional] [default to undefined]
**messageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] [default to undefined]
**limit** | **number** | Effective limit. | [optional] [default to undefined]
**addBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] [default to undefined]
**errors** | **{ [key: string]: string; }** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] [default to undefined]
**pendingDependencies** | **Array<string>** | Dependencies that are not ready. | [optional] [default to undefined]

## Enum: OtcBankMutationData.Status

* `NUMBER_1` (value: `1`)

* `NUMBER_2` (value: `2`)

* `NUMBER_3` (value: `3`)

* `NUMBER_90` (value: `90`)

* `NUMBER_99` (value: `99`)

* `NUMBER_100` (value: `100`)


## Enum: OtcBankMutationData.SupplementStatus

* `None` (value: `'none'`)

* `ToSubmit` (value: `'to_submit'`)

* `Reviewing` (value: `'reviewing'`)

* `Reject` (value: `'reject'`)

* `Pass` (value: `'pass'`)


## Enum: OtcBankMutationData.DeleteTarget

* `CurrentBank` (value: `'current_bank'`)

* `Application` (value: `'application'`)

* `ReplacedAlias` (value: `'replaced_alias'`)


