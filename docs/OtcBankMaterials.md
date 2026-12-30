# OtcBankMaterials

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**proofAccountOpening** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Proof of account opening or a bank card photo containing the holder name and account number. | [optional] [default to undefined]
**bankStatement** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Bank statements for the past three months, separate from proof of account opening. | [optional] [default to undefined]
**addressProof** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category. | [optional] [default to undefined]
**certificate** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Business activity or company registration certificate, not proof of bank account opening. | [optional] [default to undefined]
**hkIncorporationCertificate** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules. | [optional] [default to undefined]
**shareHolders** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Evidence identifying company directors and shareholders. | [optional] [default to undefined]
**hkAnnualReturn** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company. | [optional] [default to undefined]
**passport** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Identity documents for directors and shareholders; passports are recommended. | [optional] [default to undefined]
**shareHoldingStructure** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details. | [optional] [default to undefined]
**additional** | [**Array<OtcBankMaterialFile>**](OtcBankMaterialFile.md) | Additional documents. Historical funds_statement files are displayed here and are not bank statements. | [optional] [default to undefined]

