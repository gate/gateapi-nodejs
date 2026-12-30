# OtcBankListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Bank card ID (used when placing an order; the synonymous &#x60;bank_id&#x60; field has been consolidated into &#x60;id&#x60;) | [default to undefined]
**bankAccountName** | **string** | Bank account name | [default to undefined]
**bankName** | **string** | Bank name | [default to undefined]
**bankCountry** | **string** | Bank country | [optional] [default to undefined]
**bankAddress** | **string** | Bank address | [optional] [default to undefined]
**iban** | **string** | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed. | [optional] [default to undefined]
**swift** | **string** | SWIFT code | [optional] [default to undefined]
**remittanceLineNumber** | **string** | Remittance routing number | [optional] [default to undefined]
**agentBankName** | **string** | Correspondent bank name | [optional] [default to undefined]
**agentBankSwift** | **string** | Correspondent bank SWIFT code | [optional] [default to undefined]
**submitTime** | **string** | Submission time | [optional] [default to undefined]
**updateTime** | **string** | Update time | [optional] [default to undefined]
**status** | **string** | String status: 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] [default to undefined]
**isDefault** | **number** | Whether it is the default bank card. 1 - Yes, 0 - No | [optional] [default to undefined]
**bankId** | **string** | Bank ID as a decimal string. | [optional] [default to undefined]
**currentBankId** | **string** | Current effective bank ID after a successful replacement. | [optional] [default to undefined]
**bankCountryName** | **string** | Bank country or region name. | [optional] [default to undefined]
**ibanMasked** | **string** | Masked account number, displayed consistently with iban. | [optional] [default to undefined]
**isSameNameAccount** | **OtcBankListItem.IsSameNameAccount** | 0&#x3D;non-same-name; 1&#x3D;same-name, determined by the server. | [optional] [default to undefined]
**isCorporate** | **OtcBankListItem.IsCorporate** | 0&#x3D;individual bank; 1&#x3D;corporate bank. | [optional] [default to undefined]
**complianceStatus** | **OtcBankListItem.ComplianceStatus** | Compliance review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] [default to undefined]
**channelStatus** | **OtcBankListItem.ChannelStatus** | Channel review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] [default to undefined]
**channelPendingReason** | **OtcBankListItem.ChannelPendingReason &#124; null** | to_authenticate&#x3D;awaiting authentication; reviewing&#x3D;channel review in progress; null&#x3D;no applicable detail. | [optional] [default to undefined]
**supplementStatus** | **OtcBankListItem.SupplementStatus** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] [default to undefined]
**reviewVersion** | **number &#124; bigint** | Latest version of the rejected application for resubmission; do not increment it locally. | [optional] [default to undefined]
**submissionVersion** | **number** | Server-side submission round. | [optional] [default to undefined]
**allowedActions** | **Array<OtcBankListItem.AllowedActions>** | Server-authorized actions: delete&#x3D;delete; view&#x3D;details; supplement&#x3D;supplement; resubmit&#x3D;resubmit rejection; set_default&#x3D;set default; bind_new&#x3D;add a new bank. | [optional] [default to undefined]
**bindingReason** | **string** | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable. | [optional] [default to undefined]
**withdrawalRelationship** | **string** | Withdrawal relationship explanation, at most 500 characters; empty if unavailable. | [optional] [default to undefined]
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
**supplementSource** | **OtcBankListItem.SupplementSource** | none&#x3D;none; legacy_rollout&#x3D;historical migration; missing_statement&#x3D;missing bank statement. | [optional] [default to undefined]
**lifecycleRejectReason** | **OtcBankListItem.LifecycleRejectReason &#124; null** | supplement_expired&#x3D;rejected for overdue supplementation; otherwise null. | [optional] [default to undefined]

## Enum: OtcBankListItem.IsSameNameAccount

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


## Enum: OtcBankListItem.IsCorporate

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


## Enum: OtcBankListItem.ComplianceStatus

* `Pending` (value: `'pending'`)

* `Pass` (value: `'pass'`)

* `Reject` (value: `'reject'`)


## Enum: OtcBankListItem.ChannelStatus

* `Pending` (value: `'pending'`)

* `Pass` (value: `'pass'`)

* `Reject` (value: `'reject'`)


## Enum: OtcBankListItem.ChannelPendingReason

* `ToAuthenticate` (value: `'to_authenticate'`)

* `Reviewing` (value: `'reviewing'`)


## Enum: OtcBankListItem.SupplementStatus

* `None` (value: `'none'`)

* `ToSubmit` (value: `'to_submit'`)

* `Reviewing` (value: `'reviewing'`)

* `Reject` (value: `'reject'`)

* `Pass` (value: `'pass'`)


## Enum: Array&lt;OtcBankListItem.AllowedActions&gt;

* `Delete` (value: `'delete'`)

* `View` (value: `'view'`)

* `Supplement` (value: `'supplement'`)

* `Resubmit` (value: `'resubmit'`)

* `SetDefault` (value: `'set_default'`)

* `BindNew` (value: `'bind_new'`)


## Enum: OtcBankListItem.SupplementSource

* `None` (value: `'none'`)

* `LegacyRollout` (value: `'legacy_rollout'`)

* `MissingStatement` (value: `'missing_statement'`)


## Enum: OtcBankListItem.LifecycleRejectReason

* `SupplementExpired` (value: `'supplement_expired'`)


