# SendChatMessageRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**txid** | **number** | Order ID | [default to undefined]
**type** | **SendChatMessageRequest.Type** | Message type: 0 for text, 1 for files. Defaults to 0 when omitted. | [optional] [default to undefined]
**message** | **string** | Message content. For type&#x3D;0, provide text up to 500 characters. Off-platform solicitation risk checks may return risk_type&#x3D;1 and toast_msg. For type&#x3D;1, after a successful S3 upload, provide the file_key returned by pre_upload_chat_file. | [default to undefined]

## Enum: SendChatMessageRequest.Type

* `NUMBER_0` (value: `0`)

* `NUMBER_1` (value: `1`)


