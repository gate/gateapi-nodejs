# OtcBankAgreement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **string &#124; null** | Null if no agreement applies. If corporate-declaration-placeholder-v1 has no text, omit agreement fields when linking an account or submitting supplements. | [optional] [default to undefined]
**title** | **string** | Agreement title in the current language; empty when configuration or translation is incomplete. | [optional] [default to undefined]
**content** | **Array<string>** | Ordered agreement paragraphs. An empty array does not mean an agreement has been displayed. | [optional] [default to undefined]
**requiresConfirmation** | **boolean &#124; null** | A value of true means the user must explicitly accept the current agreement. A value of false means the agreement cannot be accepted now. Check pending_dependencies to distinguish a placeholder agreement whose fields may be omitted from a formal agreement that is pending. A value of null means no agreement applies. | [optional] [default to undefined]
**pendingDependencies** | **Array<string>** | An untranslated placeholder agreement returns []. When this list contains BANK_AGREEMENT_CONTENT_PENDING, the formal agreement is pending and submission returns 10010502. | [optional] [default to undefined]

