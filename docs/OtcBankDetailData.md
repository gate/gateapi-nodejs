# OtcBankDetailData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankId** | **string** | Bank ID as a decimal string. | [optional] [default to undefined]
**currentBankId** | **string** | Current effective bank ID after a successful replacement. | [optional] [default to undefined]
**bankAccountName** | **string** | Bank account holder name in plain UTF-8. | [optional] [default to undefined]
**bankName** | **string** | Bank name | [optional] [default to undefined]
**bankCountry** | **string** | Bank country or region identifier. | [optional] [default to undefined]
**bankCountryName** | **string** | Bank country or region name. | [optional] [default to undefined]
**bankAddress** | **string** | Bank address | [optional] [default to undefined]
**iban** | **string** | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed. | [optional] [default to undefined]
**ibanMasked** | **string** | Masked account number, displayed consistently with iban. | [optional] [default to undefined]
**swift** | **string** | Bank SWIFT/BIC. | [optional] [default to undefined]
**remittanceLineNumber** | **string &#124; null** | Routing number; may be empty. | [optional] [default to undefined]
**agentBankName** | **string &#124; null** | Intermediary bank name; may be empty. | [optional] [default to undefined]
**agentBankSwift** | **string &#124; null** | Intermediary bank SWIFT; may be empty. | [optional] [default to undefined]
**status** | **OtcBankDetailData.Status** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] [default to undefined]
**isDefault** | **OtcBankDetailData.IsDefault** | 0&#x3D;not default; 1&#x3D;default. | [optional] [default to undefined]
**isSameNameAccount** | **OtcBankDetailData.IsSameNameAccount** | 0&#x3D;non-same-name; 1&#x3D;same-name, determined by the server. | [optional] [default to undefined]
**isCorporate** | **OtcBankDetailData.IsCorporate** | 0&#x3D;individual bank; 1&#x3D;corporate bank. | [optional] [default to undefined]
**complianceStatus** | **OtcBankDetailData.ComplianceStatus** | Compliance review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] [default to undefined]
**channelStatus** | **OtcBankDetailData.ChannelStatus** | Channel review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] [default to undefined]
**channelPendingReason** | **OtcBankDetailData.ChannelPendingReason &#124; null** | to_authenticate&#x3D;awaiting authentication; reviewing&#x3D;channel review in progress; null&#x3D;no applicable detail. | [optional] [default to undefined]
**supplementStatus** | **OtcBankDetailData.SupplementStatus** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] [default to undefined]
**reviewVersion** | **number &#124; bigint** | Latest version of the rejected application for resubmission; do not increment it locally. | [optional] [default to undefined]
**submissionVersion** | **number** | Server-side submission round. | [optional] [default to undefined]
**allowedActions** | **Array<OtcBankDetailData.AllowedActions>** | Server-authorized actions: delete&#x3D;delete; view&#x3D;details; supplement&#x3D;supplement; resubmit&#x3D;resubmit rejection; set_default&#x3D;set default; bind_new&#x3D;add a new bank. | [optional] [default to undefined]
**bindingReason** | **string** | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable. | [optional] [default to undefined]
**withdrawalRelationship** | **string** | Withdrawal relationship explanation, at most 500 characters; empty if unavailable. | [optional] [default to undefined]
**bankMaterials** | [**OtcBankMaterialViews**](OtcBankMaterialViews.md) |  | [optional] [default to undefined]
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] [default to undefined]
**originalBankId** | **string &#124; null** | Bank ID as a decimal string. | [optional] [default to undefined]
**activeSupplementBankId** | **string &#124; null** | Bank ID as a decimal string. | [optional] [default to undefined]
**replacedByBankId** | **string &#124; null** | Bank ID as a decimal string. | [optional] [default to undefined]
**complianceMemo** | **string &#124; null** | Compliance review notes. | [optional] [default to undefined]
**channelMemo** | **string &#124; null** | Channel review notes. | [optional] [default to undefined]
**rejectReason** | **string &#124; null** | Current rejection reason. | [optional] [default to undefined]
**supplementRejectReason** | **string &#124; null** | Supplement rejection reason. | [optional] [default to undefined]
**approvedAt** | **Date &#124; null** | Approval time for the current application. UTC. | [optional] [default to undefined]
**firstApprovedAt** | **Date &#124; null** | First approval time. UTC. | [optional] [default to undefined]
**coolingOffExpireAt** | **Date &#124; null** | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC. | [optional] [default to undefined]
**deadlineAt** | **Date &#124; null** | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] [default to undefined]
**coolingOffRemainingSeconds** | **number** | Remaining cooling-off seconds. | [optional] [default to undefined]
**canOrder** | **boolean** | Whether bank lifecycle conditions allow orders; other trading admission checks still apply. | [optional] [default to undefined]
**canDelete** | **boolean** | Whether deletion is currently allowed. | [optional] [default to undefined]
**activationPending** | **boolean** | Whether both reviews passed but quota activation is pending. | [optional] [default to undefined]
**supplementOverdue** | **boolean** | Whether supplementation is overdue. | [optional] [default to undefined]
**activationBlockReason** | **string &#124; null** | BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent capacity is exhausted; null when not blocked. | [optional] [default to undefined]
**tradeBlockReason** | **string &#124; null** | BANK_COOLING_OFF&#x3D;cooling-off period; BANK_SUPPLEMENT_EXPIRED&#x3D;overdue supplementation; null when not blocked. | [optional] [default to undefined]
**supplementSource** | **OtcBankDetailData.SupplementSource** | none&#x3D;none; legacy_rollout&#x3D;historical migration; missing_statement&#x3D;missing bank statement. | [optional] [default to undefined]
**lifecycleRejectReason** | **OtcBankDetailData.LifecycleRejectReason &#124; null** | supplement_expired&#x3D;rejected for overdue supplementation; otherwise null. | [optional] [default to undefined]
**errorKey** | **string** | Business error identifier. | [optional] [default to undefined]
**messageKey** | **string** | Translation key. | [optional] [default to undefined]
**messageParams** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] [default to undefined]
**limit** | **number** | Effective limit. | [optional] [default to undefined]
**addBankPermission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] [default to undefined]
**errors** | **{ [key: string]: string; }** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] [default to undefined]
**pendingDependencies** | **Array<string>** | Dependencies that are not ready. | [optional] [default to undefined]

## Enum: OtcBankDetailData.Status

* `NUMBER_1` (value: `1`)

* `NUMBER_2` (value: `2`)

* `NUMBER_3` (value: `3`)

* `NUMBER_90` (value: `90`)

* `NUMBER_99` (value: `99`)

* `NUMBER_100` (value: `100`)


## Enum: OtcBankDetailData.IsDefault

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


## Enum: OtcBankDetailData.IsSameNameAccount

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


## Enum: OtcBankDetailData.IsCorporate

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


## Enum: OtcBankDetailData.ComplianceStatus

* `Pending` (value: `'pending'`)

* `Pass` (value: `'pass'`)

* `Reject` (value: `'reject'`)


## Enum: OtcBankDetailData.ChannelStatus

* `Pending` (value: `'pending'`)

* `Pass` (value: `'pass'`)

* `Reject` (value: `'reject'`)


## Enum: OtcBankDetailData.ChannelPendingReason

* `ToAuthenticate` (value: `'to_authenticate'`)

* `Reviewing` (value: `'reviewing'`)


## Enum: OtcBankDetailData.SupplementStatus

* `None` (value: `'none'`)

* `ToSubmit` (value: `'to_submit'`)

* `Reviewing` (value: `'reviewing'`)

* `Reject` (value: `'reject'`)

* `Pass` (value: `'pass'`)


## Enum: Array&lt;OtcBankDetailData.AllowedActions&gt;

* `Delete` (value: `'delete'`)

* `View` (value: `'view'`)

* `Supplement` (value: `'supplement'`)

* `Resubmit` (value: `'resubmit'`)

* `SetDefault` (value: `'set_default'`)

* `BindNew` (value: `'bind_new'`)


## Enum: OtcBankDetailData.SupplementSource

* `None` (value: `'none'`)

* `LegacyRollout` (value: `'legacy_rollout'`)

* `MissingStatement` (value: `'missing_statement'`)


## Enum: OtcBankDetailData.LifecycleRejectReason

* `SupplementExpired` (value: `'supplement_expired'`)


