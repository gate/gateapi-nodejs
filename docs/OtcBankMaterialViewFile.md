# OtcBankMaterialViewFile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | Controlled reference that may only be submitted within the server-authorized scope. | [optional] [default to undefined]
**fileType** | **OtcBankMaterialViewFile.FileType** | File MIME. An empty string indicates an unknown historical type and cannot be directly submitted. | [optional] [default to undefined]
**name** | **string** | Material category name. | [optional] [default to undefined]
**fileName** | **string** | Display filename; historical files may use the object basename. | [optional] [default to undefined]
**url** | **string** | Temporary preview or download URL. Do not submit it as a key; an empty value means preview is unavailable. | [optional] [default to undefined]

## Enum: OtcBankMaterialViewFile.FileType

* `ImageJpeg` (value: `'image/jpeg'`)

* `ImagePng` (value: `'image/png'`)

* `ApplicationPdf` (value: `'application/pdf'`)

* `Empty` (value: `''`)


