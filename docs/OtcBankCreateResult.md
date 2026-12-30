# OtcBankCreateResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankId** | **number &#124; bigint** | New bank ID as a JSON integer, consistent across legacy and compliance flows. | [optional] [default to undefined]
**status** | **OtcBankCreateResult.Status** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] [default to undefined]
**submissionVersion** | **number** | Server-side submission round. | [optional] [default to undefined]
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] [default to undefined]
**errorKey** | **string** | Business error identifier. | [optional] [default to undefined]
**errors** | **{ [key: string]: string; }** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] [default to undefined]

## Enum: OtcBankCreateResult.Status

* `NUMBER_1` (value: `1`)

* `NUMBER_2` (value: `2`)

* `NUMBER_3` (value: `3`)

* `NUMBER_90` (value: `90`)

* `NUMBER_99` (value: `99`)

* `NUMBER_100` (value: `100`)


