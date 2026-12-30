# OtcBankSupplementChecklistItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **string** | Supplementary document submission description | [optional] [default to undefined]
**code** | **OtcBankSupplementChecklistItem.Code** | Checklist category: proof_account_opening &#x3D; proof of bank account opening; bank_statement &#x3D; bank statements for the last three months; address_proof &#x3D; proof of address; certificate &#x3D; business or registration evidence; hk_incorporation_certificate &#x3D; Hong Kong Certificate of Incorporation; share_holders &#x3D; director and shareholder evidence; hk_annual_return &#x3D; Hong Kong NAR1 or NNC1; passport &#x3D; director and shareholder identity evidence; share_holding_structure &#x3D; ownership chart; additional &#x3D; additional evidence; id_document_front &#x3D; legacy identity document front; id_document_back &#x3D; legacy identity document back; funds_statement &#x3D; legacy funds evidence. Do not automatically map the last three legacy categories to compliance categories. | [optional] [default to undefined]
**required** | **boolean** | true&#x3D;required; false&#x3D;optional; an omitted field means applicability is unresolved and must not be treated as false. | [optional] [default to undefined]
**scope** | **OtcBankSupplementChecklistItem.Scope** | bank&#x3D;current bank; company&#x3D;company; account&#x3D;account identity. | [optional] [default to undefined]
**minFiles** | **number &#124; null** | Minimum number of files; null when applicability is unresolved. | [optional] [default to undefined]
**maxFiles** | **OtcBankSupplementChecklistItem.MaxFiles** | At most 5 files per category. | [optional] [default to undefined]
**minFileBytes** | **OtcBankSupplementChecklistItem.MinFileBytes** | At least 1 byte per file. | [optional] [default to undefined]
**maxFileBytes** | **OtcBankSupplementChecklistItem.MaxFileBytes** | At most 10485760 bytes (10MB) per file. | [optional] [default to undefined]
**allowedFileTypes** | **Array<OtcBankSupplementChecklistItem.AllowedFileTypes>** | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type. | [optional] [default to undefined]
**reuseStatus** | **OtcBankSupplementChecklistItem.ReuseStatus** | available&#x3D;reusable; unavailable&#x3D;not reusable; pending&#x3D;reuse evidence is pending. | [optional] [default to undefined]
**reusableFiles** | [**Array<OtcBankMaterialViewFile>**](OtcBankMaterialViewFile.md) |  | [optional] [default to undefined]
**reuseReason** | **string** | Reason for reuse availability or unavailability. | [optional] [default to undefined]
**zh** | **string** | Chinese label for a legacy checklist item | [optional] [default to undefined]
**en** | **string** | English label for a legacy checklist item | [optional] [default to undefined]

## Enum: OtcBankSupplementChecklistItem.Code

* `ProofAccountOpening` (value: `'proof_account_opening'`)

* `BankStatement` (value: `'bank_statement'`)

* `AddressProof` (value: `'address_proof'`)

* `Certificate` (value: `'certificate'`)

* `HkIncorporationCertificate` (value: `'hk_incorporation_certificate'`)

* `ShareHolders` (value: `'share_holders'`)

* `HkAnnualReturn` (value: `'hk_annual_return'`)

* `Passport` (value: `'passport'`)

* `ShareHoldingStructure` (value: `'share_holding_structure'`)

* `Additional` (value: `'additional'`)

* `IdDocumentFront` (value: `'id_document_front'`)

* `IdDocumentBack` (value: `'id_document_back'`)

* `FundsStatement` (value: `'funds_statement'`)


## Enum: OtcBankSupplementChecklistItem.Scope

* `Bank` (value: `'bank'`)

* `Company` (value: `'company'`)

* `Account` (value: `'account'`)


## Enum: OtcBankSupplementChecklistItem.MaxFiles

* `NUMBER_5` (value: `5`)


## Enum: OtcBankSupplementChecklistItem.MinFileBytes

* `NUMBER_1` (value: `1`)


## Enum: OtcBankSupplementChecklistItem.MaxFileBytes

* `NUMBER_10485760` (value: `10485760`)


## Enum: Array&lt;OtcBankSupplementChecklistItem.AllowedFileTypes&gt;

* `ImageJpeg` (value: `'image/jpeg'`)

* `ImagePng` (value: `'image/png'`)

* `ApplicationPdf` (value: `'application/pdf'`)


## Enum: OtcBankSupplementChecklistItem.ReuseStatus

* `Available` (value: `'available'`)

* `Unavailable` (value: `'unavailable'`)

* `Pending` (value: `'pending'`)


