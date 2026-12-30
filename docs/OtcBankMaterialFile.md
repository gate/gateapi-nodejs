# OtcBankMaterialFile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | Controlled file reference. Decode the pre-upload file_key once to obtain the plain object path; do not submit a preview URL. | [default to undefined]
**fileType** | **OtcBankMaterialFile.FileType** | Plain-text MIME type of the file. Choose a value from allowed_file_types for this material category, such as image/jpeg, image/png or application/pdf. | [default to undefined]

## Enum: OtcBankMaterialFile.FileType

* `ImageJpeg` (value: `'image/jpeg'`)

* `ImagePng` (value: `'image/png'`)

* `ApplicationPdf` (value: `'application/pdf'`)


