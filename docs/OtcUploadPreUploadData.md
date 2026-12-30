# OtcUploadPreUploadData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fileKey** | **string** | Base64 file path. Pass it unchanged for payment receipts. Decode once for the key in bank_materials and relationship_proof. | [default to undefined]
**url** | **string** | S3 direct upload URL | [default to undefined]
**fields** | [**OtcUploadPreUploadPolicyFields**](OtcUploadPreUploadPolicyFields.md) |  | [default to undefined]
**expiresIn** | **number** | Policy validity period in seconds; currently 5400 (90 minutes); aligns with &#x60;expiration&#x60; in &#x60;fields.Policy&#x60;; call this endpoint again after expiry | [default to undefined]

