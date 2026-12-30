# OtcBankQuota

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ownerUid** | **string** | Original user UID owning the quota; it is not a client-selectable request parameter. | [optional] [default to undefined]
**totalLimit** | **number** | Cumulative bank limit. | [optional] [default to undefined]
**totalOccupiedCount** | **number** | Cumulative occupied count, including occupied pending review groups. | [optional] [default to undefined]
**activeLimit** | **number** | Concurrent approved-bank limit. | [optional] [default to undefined]
**activeCount** | **number** | Current number of approved logical bank groups. | [optional] [default to undefined]
**totalRemaining** | **number** | Remaining cumulative capacity. | [optional] [default to undefined]
**activeRemaining** | **number** | Remaining concurrent capacity. | [optional] [default to undefined]

