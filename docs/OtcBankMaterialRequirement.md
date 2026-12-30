# OtcBankMaterialRequirement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **OtcBankMaterialRequirement.Code** | Material category: proof_account_opening&#x3D;Proof of account opening or a bank card photo containing the holder name and account number.; bank_statement&#x3D;Bank statements for the past three months, separate from proof of account opening.; address_proof&#x3D;Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.; certificate&#x3D;Business activity or company registration certificate, not proof of bank account opening.; hk_incorporation_certificate&#x3D;Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.; share_holders&#x3D;Evidence identifying company directors and shareholders.; hk_annual_return&#x3D;Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.; passport&#x3D;Identity documents for directors and shareholders; passports are recommended.; share_holding_structure&#x3D;Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.; additional&#x3D;Additional documents. Historical funds_statement files are displayed here and are not bank statements. | [default to undefined]
**required** | **boolean** | true&#x3D;required; false&#x3D;optional; an omitted field means applicability is unresolved and must not be treated as false. | [optional] [default to undefined]
**scope** | **OtcBankMaterialRequirement.Scope** | bank&#x3D;current bank; company&#x3D;company; account&#x3D;account identity. | [optional] [default to undefined]
**minFiles** | **number &#124; null** | Minimum number of files; null when applicability is unresolved. | [optional] [default to undefined]
**maxFiles** | **OtcBankMaterialRequirement.MaxFiles** | At most 5 files per category. | [optional] [default to undefined]
**minFileBytes** | **OtcBankMaterialRequirement.MinFileBytes** | At least 1 byte per file. | [optional] [default to undefined]
**maxFileBytes** | **OtcBankMaterialRequirement.MaxFileBytes** | At most 10485760 bytes (10MB) per file. | [optional] [default to undefined]
**allowedFileTypes** | **Array<OtcBankMaterialRequirement.AllowedFileTypes>** | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type. | [optional] [default to undefined]
**reuseStatus** | **OtcBankMaterialRequirement.ReuseStatus** | available&#x3D;reusable; unavailable&#x3D;not reusable; pending&#x3D;reuse evidence is pending. | [optional] [default to undefined]
**reusableFiles** | [**Array<OtcBankMaterialViewFile>**](OtcBankMaterialViewFile.md) |  | [optional] [default to undefined]
**reuseReason** | **string** | Reason for reuse availability or unavailability. | [optional] [default to undefined]

## Enum: OtcBankMaterialRequirement.Code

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


## Enum: OtcBankMaterialRequirement.Scope

* `Bank` (value: `'bank'`)

* `Company` (value: `'company'`)

* `Account` (value: `'account'`)


## Enum: OtcBankMaterialRequirement.MaxFiles

* `NUMBER_5` (value: `5`)


## Enum: OtcBankMaterialRequirement.MinFileBytes

* `NUMBER_1` (value: `1`)


## Enum: OtcBankMaterialRequirement.MaxFileBytes

* `NUMBER_10485760` (value: `10485760`)


## Enum: Array&lt;OtcBankMaterialRequirement.AllowedFileTypes&gt;

* `ImageJpeg` (value: `'image/jpeg'`)

* `ImagePng` (value: `'image/png'`)

* `ApplicationPdf` (value: `'application/pdf'`)


## Enum: OtcBankMaterialRequirement.ReuseStatus

* `Available` (value: `'available'`)

* `Unavailable` (value: `'unavailable'`)

* `Pending` (value: `'pending'`)


