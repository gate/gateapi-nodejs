# P2pPreUploadChatFileResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | S3 POST upload URL. Use it before the credentials expire. | [optional] [default to undefined]
**fields** | **{ [key: string]: string; }** | Signed S3 form fields. Submit all keys and values unchanged when uploading. | [optional] [default to undefined]
**fileKey** | **string** | Chat file identifier. After uploading, use it as message in [send_chat_message](#send-text-message) with type&#x3D;1. | [optional] [default to undefined]

