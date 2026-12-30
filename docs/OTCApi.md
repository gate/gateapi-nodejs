# OTCApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createOtcQuote**](OTCApi.md#createOtcQuote) | **POST** /otc/quote | Fiat and stablecoin quote
[**createOtcOrder**](OTCApi.md#createOtcOrder) | **POST** /otc/order/create | Create fiat order
[**createStableCoinOrder**](OTCApi.md#createStableCoinOrder) | **POST** /otc/stable_coin/order/create | Create stablecoin order
[**getBankListInnerPath**](OTCApi.md#getBankListInnerPath) | **GET** /otc/bank/list | Get user bank card list
[**createOtcBank**](OTCApi.md#createOtcBank) | **POST** /otc/bank/create | Create bank card
[**deleteOtcBank**](OTCApi.md#deleteOtcBank) | **POST** /otc/bank/delete | Delete bank card
[**setDefaultOtcBank**](OTCApi.md#setDefaultOtcBank) | **POST** /otc/bank/set_default | Set default bank card
[**getOtcBankSupplementChecklist**](OTCApi.md#getOtcBankSupplementChecklist) | **GET** /otc/bank/bank_supplement_checklist | Query the checklist of materials to supplement for a bank card
[**submitOtcBankPersonalSupplement**](OTCApi.md#submitOtcBankPersonalSupplement) | **POST** /otc/bank/personal/bank_supplement | Submit Bank Card Supplement Materials (Personal)
[**submitOtcBankEnterpriseSupplement**](OTCApi.md#submitOtcBankEnterpriseSupplement) | **POST** /otc/bank/enterprise/bank_supplement | Submit Bank Card Supplement Materials (Enterprise)
[**getOtcBankRequirements**](OTCApi.md#getOtcBankRequirements) | **GET** /otc/bank/requirements | Query bank compliance requirements and quota
[**getOtcBankDetail**](OTCApi.md#getOtcBankDetail) | **GET** /otc/bank/detail | Query bank details and categorized materials
[**getOtcBankSupplementSummary**](OTCApi.md#getOtcBankSupplementSummary) | **GET** /otc/bank/supplement_summary | Query pending bank supplementation
[**submitOtcBankComplianceSupplement**](OTCApi.md#submitOtcBankComplianceSupplement) | **POST** /otc/bank/supplement | Submit bank compliance supplementation
[**resubmitOtcBank**](OTCApi.md#resubmitOtcBank) | **POST** /otc/bank/resubmit | Resubmit a rejected bank application
[**createOtcUploadPreUpload**](OTCApi.md#createOtcUploadPreUpload) | **POST** /otc/upload/pre_upload | Pre-upload file (temporary bucket)
[**markOtcOrderPaid**](OTCApi.md#markOtcOrderPaid) | **POST** /otc/order/paid | Mark fiat order as paid (deposit confirmation)
[**cancelOtcOrder**](OTCApi.md#cancelOtcOrder) | **POST** /otc/order/cancel | Fiat order cancellation
[**listOtcOrders**](OTCApi.md#listOtcOrders) | **GET** /otc/order/list | Fiat order list
[**listStableCoinOrders**](OTCApi.md#listStableCoinOrders) | **GET** /otc/stable_coin/order/list | Stablecoin order list
[**getStableCoinOrderDetail**](OTCApi.md#getStableCoinOrderDetail) | **GET** /otc/stable_coin/order/detail | Stablecoin order details
[**getOtcOrderDetail**](OTCApi.md#getOtcOrderDetail) | **GET** /otc/order/detail | Fiat order details


## createOtcQuote

> Promise<{ response: http.IncomingMessage; body: OtcQuoteResponse; }> createOtcQuote(otcQuoteRequest)

Fiat and stablecoin quote

Get a fiat or stablecoin quote. Supports PAY and GET. When Global compliance is enabled, a fiat quote checks the bank account only if create_quote_token&#x3D;1 and the settlement method requires a bank account. If bank_id is omitted or set to 0, the server may check the default bank account it selects.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const otcQuoteRequest = new OtcQuoteRequest(); // OtcQuoteRequest | 
api.createOtcQuote(otcQuoteRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcQuoteRequest** | [**OtcQuoteRequest**](OtcQuoteRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcQuoteResponse; }> [OtcQuoteResponse](OtcQuoteResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## createOtcOrder

> Promise<{ response: http.IncomingMessage; body: OtcOrderCreateResponse; }> createOtcOrder(otcOrderRequest)

Create fiat order

Create a fiat order. Use BUY for deposits and SELL for withdrawals. The optional &#x60;merchant_order_id&#x60; is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns &#x60;10010400&#x60;. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original &#x60;quote_token&#x60; and amount strings. If the order already exists, the retry returns the original creation &#x60;data&#x60;. Query the order details for its current status. Code &#x60;71100049&#x60; means that processing is in progress or the request rate is too high. Check again later. If FX confirmation times out, look up the order using the original ID. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns &#x60;71100051&#x60;. Bank eligibility is checked again when required. If the account has been replaced and the bank details are unchanged, you can still use the previous ID. Otherwise, select the account again and request a new quote.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
api.createOtcOrder({ type: "BUY", side: "FIAT", cryptoCurrency: "USDT", fiatCurrency: "USD", cryptoAmount: "299700", fiatAmount: "300000", bankId: "2", quoteToken: "YOUR_QUOTE_TOKEN", merchantOrderId: "FIAT-265" })
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcOrderRequest** | [**OtcOrderRequest**](OtcOrderRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcOrderCreateResponse; }> [OtcOrderCreateResponse](OtcOrderCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## createStableCoinOrder

> Promise<{ response: http.IncomingMessage; body: OtcStableCoinOrderCreateResponse; }> createStableCoinOrder(otcStableCoinOrderRequest)

Create stablecoin order

Create a stablecoin order. All request body fields except &#x60;promotion_code&#x60; and &#x60;merchant_order_id&#x60; are required. The optional &#x60;merchant_order_id&#x60; is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns &#x60;10010400&#x60;. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original &#x60;quote_token&#x60; and amount strings. If the order already exists, the retry returns the original creation &#x60;data&#x60;. Query the order details for its current status. Code &#x60;71100049&#x60; means that processing is in progress or the request rate is too high. Check again later. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns &#x60;71100051&#x60;.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
api.createStableCoinOrder({ payCoin: "USDT", getCoin: "USDC", payAmount: "1000", getAmount: "999", side: "PAY", quoteToken: "YOUR_QUOTE_TOKEN", merchantOrderId: "SC-82" })
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcStableCoinOrderRequest** | [**OtcStableCoinOrderRequest**](OtcStableCoinOrderRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcStableCoinOrderCreateResponse; }> [OtcStableCoinOrderCreateResponse](OtcStableCoinOrderCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## getBankListInnerPath

> Promise<{ response: http.IncomingMessage; body: OtcBankListResponse; }> getBankListInnerPath(opts)

Get user bank card list

List the bank cards you can select when placing an order. The list includes review status, available actions and limits. Query the bank account details to view attachments. Filter by full IBAN or bank name. If you specify both, a card must match both filters. Blank values are ignored. If no cards match, &#x60;data.lists&#x60; is an empty array. Use &#x60;is_same_name_account&#x60; to filter by whether the account holder name matches. **Default card**: The &#x60;is_default&#x60; field identifies the default card (1). No separate call to the deprecated default card endpoint is needed.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
api.getBankListInnerPath({ iban: "GB82 WEST 12345698765432", bankName: "example" })
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **iban** | **string**| Full IBAN, up to 128 bytes. Matching ignores whitespace and case. | [optional] [default to undefined]
 **bankName** | **string**| Bank name substring, up to 255 characters. Matching ignores case and leading or trailing whitespace. | [optional] [default to undefined]
 **isSameNameAccount** | **IsSameNameAccount**| 0&#x3D;non-same-name only; 1&#x3D;same-name only; omitted&#x3D;all. | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcBankListResponse; }> [OtcBankListResponse](OtcBankListResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## createOtcBank

> Promise<{ response: http.IncomingMessage; body: OtcBankCreateResponse; }> createOtcBank(bankAccountName, bankName, bankCountry, bankAddress, iban, swift, opts)

Create bank card

Same-name accounts require proof of account opening and statements for the last three months. API linking requires no proof of address or liveness check. Omit agreement fields when the placeholder requires no confirmation.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const bankAccountName = "bankAccountName_example"; // string | Bank account holder name in plain UTF-8.
const bankName = "bankName_example"; // string | 
const bankCountry = "bankCountry_example"; // string | 
const bankAddress = "bankAddress_example"; // string | 
const iban = "iban_example"; // string | 
const swift = "swift_example"; // string | 
const opts = {
  'remittanceLineNumber': "remittanceLineNumber_example", // string | 
  'agentBankName': "agentBankName_example", // string | 
  'agentBankSwift': "agentBankSwift_example", // string | 
  'documentationFile': "documentationFile_example", // string | Multipart direct upload; mutually exclusive with documentation_file_key
  'documentationFileKey': "documentationFileKey_example", // string | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted)
  'fileType': "fileType_example", // string | Required when using documentation_file_key; plaintext MIME or its base64
  'requestId': "requestId_example", // string | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.
  'materialSchemaVersion': 56, // number | 2=categorized material schema.
  'bankMaterials': "bankMaterials_example", // string | JSON object text containing categorized key/file_type references. An empty object does not clear all categories.
  'bindingReason': "bindingReason_example", // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.
  'withdrawalRelationship': "withdrawalRelationship_example", // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.
  'agreementVersion': "agreementVersion_example", // string | Send agreement.version only when requires_confirmation=true.
  'agreementAccepted': True // boolean | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.
};
api.createOtcBank(bankAccountName, bankName, bankCountry, bankAddress, iban, swift, opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bankAccountName** | **string**| Bank account holder name in plain UTF-8. | [default to undefined]
 **bankName** | **string**|  | [default to undefined]
 **bankCountry** | **string**|  | [default to undefined]
 **bankAddress** | **string**|  | [default to undefined]
 **iban** | **string**|  | [default to undefined]
 **swift** | **string**|  | [default to undefined]
 **remittanceLineNumber** | **string**|  | [optional] [default to undefined]
 **agentBankName** | **string**|  | [optional] [default to undefined]
 **agentBankSwift** | **string**|  | [optional] [default to undefined]
 **documentationFile** | **string**| Multipart direct upload; mutually exclusive with documentation_file_key | [optional] [default to undefined]
 **documentationFileKey** | **string**| Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional] [default to undefined]
 **fileType** | **string**| Required when using documentation_file_key; plaintext MIME or its base64 | [optional] [default to undefined]
 **requestId** | **string**| Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] [default to undefined]
 **materialSchemaVersion** | **MaterialSchemaVersion**| 2&#x3D;categorized material schema. | [optional] [default to undefined]
 **bankMaterials** | **string**| JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional] [default to undefined]
 **bindingReason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] [default to undefined]
 **withdrawalRelationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] [default to undefined]
 **agreementVersion** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] [default to undefined]
 **agreementAccepted** | **boolean**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcBankCreateResponse; }> [OtcBankCreateResponse](OtcBankCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

## deleteOtcBank

> Promise<{ response: http.IncomingMessage; body: OtcActionResponse; }> deleteOtcBank(otcBankIdRequest)

Delete bank card

Delete a bank account when permitted, including the default account.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const otcBankIdRequest = new OtcBankIdRequest(); // OtcBankIdRequest | 
api.deleteOtcBank(otcBankIdRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcBankIdRequest** | [**OtcBankIdRequest**](OtcBankIdRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcActionResponse; }> [OtcActionResponse](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## setDefaultOtcBank

> Promise<{ response: http.IncomingMessage; body: OtcActionResponse; }> setDefaultOtcBank(otcBankIdRequest)

Set default bank card

Set a bank account as the default if allowed_actions includes set_default.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const otcBankIdRequest = new OtcBankIdRequest(); // OtcBankIdRequest | 
api.setDefaultOtcBank(otcBankIdRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcBankIdRequest** | [**OtcBankIdRequest**](OtcBankIdRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcActionResponse; }> [OtcActionResponse](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## getOtcBankSupplementChecklist

> Promise<{ response: http.IncomingMessage; body: OtcBankSupplementChecklistResponse; }> getOtcBankSupplementChecklist(bankId, opts)

Query the checklist of materials to supplement for a bank card

Get the required documents by original bank_id. Use user_type to select the personal or enterprise endpoint.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const bankId = "bankId_example"; // string | ID of the original bank account, from the id field in the bank account list.
const opts = {
  'supplementType': "supplementType_example" // 'material_supplement' | 'compliance_supplement' | 
};
api.getOtcBankSupplementChecklist(bankId, opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bankId** | **string**| ID of the original bank account, from the id field in the bank account list. | [default to undefined]
 **supplementType** | **SupplementType**|  | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcBankSupplementChecklistResponse; }> [OtcBankSupplementChecklistResponse](OtcBankSupplementChecklistResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## submitOtcBankPersonalSupplement

> Promise<{ response: http.IncomingMessage; body: OtcActionResponse; }> submitOtcBankPersonalSupplement(bankId, opts)

Submit Bank Card Supplement Materials (Personal)

Submit documents for a personal bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const bankId = "bankId_example"; // string | 
const opts = {
  'idDocumentFront': "idDocumentFront_example", // string | ID document front-side file content (multipart file field, binary/Base64)
  'idDocumentBack': "idDocumentBack_example", // string | ID document back-side file content (multipart file field, binary/Base64)
  'addressProof': "addressProof_example", // string | Proof-of-address file content (multipart file field, binary/Base64)
  'relationshipProof': "relationshipProof_example", // string | Optional. JSON string of relationship_proof.
  'supplementType': "supplementType_example", // string | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.
  'requestId': "requestId_example", // string | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.
  'materialSchemaVersion': 56, // number | 2=categorized material schema.
  'bindingReason': "bindingReason_example", // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.
  'withdrawalRelationship': "withdrawalRelationship_example", // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.
  'agreementVersion': "agreementVersion_example", // string | Send agreement.version only when requires_confirmation=true.
  'agreementAccepted': True, // boolean | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.
  'bankMaterials': "bankMaterials_example" // string | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.
};
api.submitOtcBankPersonalSupplement(bankId, opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bankId** | **string**|  | [default to undefined]
 **idDocumentFront** | **string**| ID document front-side file content (multipart file field, binary/Base64) | [optional] [default to undefined]
 **idDocumentBack** | **string**| ID document back-side file content (multipart file field, binary/Base64) | [optional] [default to undefined]
 **addressProof** | **string**| Proof-of-address file content (multipart file field, binary/Base64) | [optional] [default to undefined]
 **relationshipProof** | **string**| Optional. JSON string of relationship_proof. | [optional] [default to undefined]
 **supplementType** | **SupplementType**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] [default to undefined]
 **requestId** | **string**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] [default to undefined]
 **materialSchemaVersion** | **MaterialSchemaVersion**| 2&#x3D;categorized material schema. | [optional] [default to undefined]
 **bindingReason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] [default to undefined]
 **withdrawalRelationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] [default to undefined]
 **agreementVersion** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] [default to undefined]
 **agreementAccepted** | **boolean**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] [default to undefined]
 **bankMaterials** | **string**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcActionResponse; }> [OtcActionResponse](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

## submitOtcBankEnterpriseSupplement

> Promise<{ response: http.IncomingMessage; body: OtcActionResponse; }> submitOtcBankEnterpriseSupplement(bankId, opts)

Submit Bank Card Supplement Materials (Enterprise)

Submit documents for an enterprise bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const bankId = "bankId_example"; // string | 
const opts = {
  'uid': "uid_example", // string | 
  'certificate': "certificate_example", // string | Business license / registration certificate file content (multipart file field, binary/Base64)
  'shareHolders': "shareHolders_example", // string | Register of shareholders file content (multipart file field, binary/Base64)
  'passport': "passport_example", // string | Legal representative / shareholder passport file content (multipart file field, binary/Base64)
  'shareHoldingStructure': "shareHoldingStructure_example", // string | Ownership structure chart file content (multipart file field, binary/Base64)
  'fundsStatement': "fundsStatement_example", // string | Proof-of-funds file content (multipart file field, binary/Base64, optional)
  'additional': "additional_example", // string | Other supplementary material file content (multipart file field, binary/Base64, optional)
  'relationshipProof': "relationshipProof_example", // string | Optional. JSON string of relationship_proof.
  'supplementType': "supplementType_example", // string | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.
  'requestId': "requestId_example", // string | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.
  'materialSchemaVersion': 56, // number | 2=categorized material schema.
  'bindingReason': "bindingReason_example", // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.
  'withdrawalRelationship': "withdrawalRelationship_example", // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.
  'agreementVersion': "agreementVersion_example", // string | Send agreement.version only when requires_confirmation=true.
  'agreementAccepted': True, // boolean | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.
  'bankMaterials': "bankMaterials_example" // string | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.
};
api.submitOtcBankEnterpriseSupplement(bankId, opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bankId** | **string**|  | [default to undefined]
 **uid** | **string**|  | [optional] [default to undefined]
 **certificate** | **string**| Business license / registration certificate file content (multipart file field, binary/Base64) | [optional] [default to undefined]
 **shareHolders** | **string**| Register of shareholders file content (multipart file field, binary/Base64) | [optional] [default to undefined]
 **passport** | **string**| Legal representative / shareholder passport file content (multipart file field, binary/Base64) | [optional] [default to undefined]
 **shareHoldingStructure** | **string**| Ownership structure chart file content (multipart file field, binary/Base64) | [optional] [default to undefined]
 **fundsStatement** | **string**| Proof-of-funds file content (multipart file field, binary/Base64, optional) | [optional] [default to undefined]
 **additional** | **string**| Other supplementary material file content (multipart file field, binary/Base64, optional) | [optional] [default to undefined]
 **relationshipProof** | **string**| Optional. JSON string of relationship_proof. | [optional] [default to undefined]
 **supplementType** | **SupplementType**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] [default to undefined]
 **requestId** | **string**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] [default to undefined]
 **materialSchemaVersion** | **MaterialSchemaVersion**| 2&#x3D;categorized material schema. | [optional] [default to undefined]
 **bindingReason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] [default to undefined]
 **withdrawalRelationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] [default to undefined]
 **agreementVersion** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] [default to undefined]
 **agreementAccepted** | **boolean**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] [default to undefined]
 **bankMaterials** | **string**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcActionResponse; }> [OtcActionResponse](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

## getOtcBankRequirements

> Promise<{ response: http.IncomingMessage; body: OtcBankRequirementsResponse; }> getOtcBankRequirements(opts)

Query bank compliance requirements and quota

When adding a bank account, first call this endpoint without parameters to check your quota. An empty data.items array at this step does not mean that no documents are required. Then pass the account holder name in plain UTF-8 text as bank_account_name to retrieve the required documents and agreement. To supplement an existing account, pass its bank_id to retrieve the documents already on file.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const opts = {
  'bankId': "1001", // string | Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account.
  'bankAccountName': "bankAccountName_example" // string | Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id.
};
api.getOtcBankRequirements(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bankId** | **string**| Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account. | [optional] [default to undefined]
 **bankAccountName** | **string**| Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id. | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcBankRequirementsResponse; }> [OtcBankRequirementsResponse](OtcBankRequirementsResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## getOtcBankDetail

> Promise<{ response: http.IncomingMessage; body: OtcBankDetailResponse; }> getOtcBankDetail(bankId)

Query bank details and categorized materials

Get bank details and documents by category. Account fields are returned directly in data.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const bankId = "1001"; // string | ID of the bank account to retrieve, from the id field in the bank account list.
api.getOtcBankDetail(bankId)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bankId** | **string**| ID of the bank account to retrieve, from the id field in the bank account list. | [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcBankDetailResponse; }> [OtcBankDetailResponse](OtcBankDetailResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## getOtcBankSupplementSummary

> Promise<{ response: http.IncomingMessage; body: OtcBankSupplementSummaryResponse; }> getOtcBankSupplementSummary()

Query pending bank supplementation

Get the count and deadline for bank accounts awaiting additional information from the user. Applications under review are excluded. Read data.has_pending only when code&#x3D;0. A value of false means no records currently require additional information.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
api.getOtcBankSupplementSummary()
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters

This endpoint does not need any parameter.

### Return type

Promise<{ response: AxiosResponse; body: OtcBankSupplementSummaryResponse; }> [OtcBankSupplementSummaryResponse](OtcBankSupplementSummaryResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## submitOtcBankComplianceSupplement

> Promise<{ response: http.IncomingMessage; body: OtcBankMutationResponse; }> submitOtcBankComplianceSupplement(otcBankSupplementRequest)

Submit bank compliance supplementation

Pass the original bank account ID as original_bank_id to submit supporting documents and explanations. You cannot change the bank details. The new account replaces the original one after both compliance and channel approval.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const otcBankSupplementRequest = new OtcBankSupplementRequest(); // OtcBankSupplementRequest | 
api.submitOtcBankComplianceSupplement(otcBankSupplementRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcBankSupplementRequest** | [**OtcBankSupplementRequest**](OtcBankSupplementRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcBankMutationResponse; }> [OtcBankMutationResponse](OtcBankMutationResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## resubmitOtcBank

> Promise<{ response: http.IncomingMessage; body: OtcBankMutationResponse; }> resubmitOtcBank(otcBankResubmitRequest)

Resubmit a rejected bank application

Pass the bank_id of the rejected application and the latest review_version. If a request for additional documents was rejected, use the ID of that rejected submission. Omit iban if the account number is unchanged. Otherwise, provide the full account number.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const otcBankResubmitRequest = new OtcBankResubmitRequest(); // OtcBankResubmitRequest | 
api.resubmitOtcBank(otcBankResubmitRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcBankResubmitRequest** | [**OtcBankResubmitRequest**](OtcBankResubmitRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcBankMutationResponse; }> [OtcBankMutationResponse](OtcBankMutationResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## createOtcUploadPreUpload

> Promise<{ response: http.IncomingMessage; body: OtcUploadPreUploadResponse; }> createOtcUploadPreUpload(otcUploadPreUploadRequest)

Pre-upload file (temporary bucket)

Get temporary upload credentials. Post fields unchanged to url, add file last (1 byte to 10 MB), then submit the business request after upload.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const otcUploadPreUploadRequest = new OtcUploadPreUploadRequest(); // OtcUploadPreUploadRequest | 
api.createOtcUploadPreUpload(otcUploadPreUploadRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcUploadPreUploadRequest** | [**OtcUploadPreUploadRequest**](OtcUploadPreUploadRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcUploadPreUploadResponse; }> [OtcUploadPreUploadResponse](OtcUploadPreUploadResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## markOtcOrderPaid

> Promise<{ response: http.IncomingMessage; body: OtcActionResponse; }> markOtcOrderPaid(otcMarkOrderPaidRequest)

Mark fiat order as paid (deposit confirmation)

Mark a fiat buy order as paid (deposit confirmation). **A user payment receipt must be uploaded**: &#x60;payment_receipt_file_key&#x60; is required; supported formats are jpg / jpeg / png / pdf, with a maximum size of 10 MB per file (validated jointly by the service and gateway). The compatible field name &#x60;payment_receipt&#x60; depends on the gateway and production contract. The persisted field is &#x60;otc_trade_record.payment_receipt_file_key&#x60;. The Pay Inner path is &#x60;POST .../pay/order_set_paid&#x60; (which commonly identifies orders by &#x60;client_order_id&#x60;); the Inner path corresponding to this OpenAPI operation, &#x60;POST /order/paid&#x60;, still primarily uses &#x60;order_id&#x60;. If the gateway standardizes on the merchant order ID, follow the gateway documentation.  **Recommended pre-upload flow**: first call &#x60;POST /otc/upload/pre_upload&#x60; (&#x60;scene&#x3D;general&#x60;) and upload directly to the temporary bucket, then pass the returned **base64 &#x60;file_key&#x60; unchanged** (do not decode) to this endpoint. The service validates the uid and object existence before moving the object to the production bucket. A cross-user key returns &#x60;Invalid parameters file_key&#x60;; an object that has not been uploaded returns &#x60;Invalid parameters file not uploaded&#x60;. The legacy flow using a base64 key for an object uploaded directly to the production bucket remains supported.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const otcMarkOrderPaidRequest = new OtcMarkOrderPaidRequest(); // OtcMarkOrderPaidRequest | 
api.markOtcOrderPaid(otcMarkOrderPaidRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otcMarkOrderPaidRequest** | [**OtcMarkOrderPaidRequest**](OtcMarkOrderPaidRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: OtcActionResponse; }> [OtcActionResponse](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## cancelOtcOrder

> Promise<{ response: http.IncomingMessage; body: OtcActionResponse; }> cancelOtcOrder(orderId)

Fiat order cancellation

Cancel fiat order

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const orderId = "orderId_example"; // string | Order ID
api.cancelOtcOrder(orderId)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **string**| Order ID | [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcActionResponse; }> [OtcActionResponse](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listOtcOrders

> Promise<{ response: http.IncomingMessage; body: OtcOrderListResponse; }> listOtcOrders(opts)

Fiat order list

Query the fiat order list with filters such as type, currency, time range, and status

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const opts = {
  'type': "type_example", // string | BUY for on-ramp, SELL for off-ramp
  'fiatCurrency': "fiatCurrency_example", // string | Fiat currency
  'cryptoCurrency': "cryptoCurrency_example", // string | Digital currency
  'startTime': "startTime_example", // string | starttime   for example : 2025-09-09
  'endTime': "endTime_example", // string | endtime  for example :2025-09-09
  'status': "status_example", // string | DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed
  'pn': "pn_example", // string | Page number
  'ps': "ps_example" // string | Number of items per page
};
api.listOtcOrders(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type** | **string**| BUY for on-ramp, SELL for off-ramp | [optional] [default to undefined]
 **fiatCurrency** | **string**| Fiat currency | [optional] [default to undefined]
 **cryptoCurrency** | **string**| Digital currency | [optional] [default to undefined]
 **startTime** | **string**| starttime   for example : 2025-09-09 | [optional] [default to undefined]
 **endTime** | **string**| endtime  for example :2025-09-09 | [optional] [default to undefined]
 **status** | **string**| DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed | [optional] [default to undefined]
 **pn** | **string**| Page number | [optional] [default to undefined]
 **ps** | **string**| Number of items per page | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcOrderListResponse; }> [OtcOrderListResponse](OtcOrderListResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listStableCoinOrders

> Promise<{ response: http.IncomingMessage; body: OtcStableCoinOrderListResponse; }> listStableCoinOrders(opts)

Stablecoin order list

Query stablecoin order list with filtering by currency, time range, status, etc.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
const opts = {
  'pageSize': "10", // string | Number of records per page
  'pageNumber': "1", // string | Page number
  'coinName': "USDT", // string | ordercurrency
  'startTime': "startTime_example", // string | Start Time
  'endTime': "endTime_example", // string | End time
  'status': "status_example" // string | Status: PROCESSING: in progress / DONE：completed / FAILED: failed
};
api.listStableCoinOrders(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageSize** | **string**| Number of records per page | [optional] [default to undefined]
 **pageNumber** | **string**| Page number | [optional] [default to undefined]
 **coinName** | **string**| ordercurrency | [optional] [default to undefined]
 **startTime** | **string**| Start Time | [optional] [default to undefined]
 **endTime** | **string**| End time | [optional] [default to undefined]
 **status** | **string**| Status: PROCESSING: in progress / DONE：completed / FAILED: failed | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcStableCoinOrderListResponse; }> [OtcStableCoinOrderListResponse](OtcStableCoinOrderListResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## getStableCoinOrderDetail

> Promise<{ response: http.IncomingMessage; body: OtcStableCoinOrderDetailResponse; }> getStableCoinOrderDetail(opts)

Stablecoin order details

Retrieve one online stablecoin order for the current user. Provide exactly one of &#x60;order_id&#x60; and &#x60;merchant_order_id&#x60;. For an online order with a merchant order ID, both lookup methods return the stored &#x60;merchant_order_id&#x60;. The field is omitted if no ID was assigned. For example, if the creation response was lost, use &#x60;GET /otc/stable_coin/order/detail?merchant_order_id&#x3D;SC-82&#x60;. The Flash Swap ID, &#x60;client_order_id&#x60;, cannot be used for this query. The strings &#x60;pay_amount&#x60;, &#x60;get_amount&#x60;, &#x60;actual_get_amount&#x60; and &#x60;rate&#x60; are scaled by 10^8. Divide each by 10^8 for the actual value. The order list returns display values. Before funds are issued, &#x60;actual_get_amount&#x60; may be null. No conversion is needed in that case. A response with &#x60;code&#x3D;0&#x60; indicates a successful query. The order status is &#x60;PROCESSING&#x60; (in progress), &#x60;DONE&#x60; (completed) or &#x60;FAILED&#x60; (failed). The &#x60;transfer_status&#x60; field retains the raw transfer status.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
api.getStableCoinOrderDetail({ merchantOrderId: "SC-82" })
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **number &#124; bigint**| Platform order ID from data.order_id in the creation response or data.lists[].id in the order list. Specify this or merchant_order_id. | [optional] [default to undefined]
 **merchantOrderId** | **string**| Merchant order ID supplied at creation. Specify this or order_id. | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: OtcStableCoinOrderDetailResponse; }> [OtcStableCoinOrderDetailResponse](OtcStableCoinOrderDetailResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## getOtcOrderDetail

> Promise<{ response: http.IncomingMessage; body: OtcOrderDetailResponse; }> getOtcOrderDetail(opts)

Fiat order details

Retrieve a fiat order for the current user. Provide exactly one of &#x60;order_id&#x60; and &#x60;merchant_order_id&#x60;. For an online order with a merchant order ID, both lookup methods return the stored &#x60;merchant_order_id&#x60;. The field is omitted if no ID was assigned. Only online orders support lookup by merchant order ID, for example &#x60;GET /otc/order/detail?merchant_order_id&#x3D;FIAT-265&#x60;. Omit &#x60;order_type&#x60; or set it to &#x60;1&#x60; for this lookup.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.OTCApi(client);
api.getOtcOrderDetail({ merchantOrderId: "FIAT-265" })
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **string**| Platform order ID. Specify this or merchant_order_id. | [optional] [default to undefined]
 **merchantOrderId** | **string**| Merchant order ID supplied at creation. Specify this or order_id. | [optional] [default to undefined]
 **orderType** | **OrderType**| Order type. 1 for online, 2 for offline. When querying by merchant order ID, omit this parameter or use 1. | [optional] [default to 1]

### Return type

Promise<{ response: AxiosResponse; body: OtcOrderDetailResponse; }> [OtcOrderDetailResponse](OtcOrderDetailResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json
