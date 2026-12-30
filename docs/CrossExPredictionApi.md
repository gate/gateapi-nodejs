# CrossExPredictionApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**listCrossexPredictionRuleSymbols**](CrossExPredictionApi.md#listCrossexPredictionRuleSymbols) | **GET** /crossex/prediction/rule/symbols | List prediction market trading rules
[**getCrossexFundAccount**](CrossExPredictionApi.md#getCrossexFundAccount) | **GET** /crossex/fund_accounts | Get prediction market account balances
[**createCrossexPredictionOrder**](CrossExPredictionApi.md#createCrossexPredictionOrder) | **POST** /crossex/prediction/orders | Place a prediction market order
[**getCrossexPredictionOrder**](CrossExPredictionApi.md#getCrossexPredictionOrder) | **GET** /crossex/prediction/orders/{order_id} | Get a prediction market order
[**cancelCrossexPredictionOrder**](CrossExPredictionApi.md#cancelCrossexPredictionOrder) | **DELETE** /crossex/prediction/orders/{order_id} | Cancel a prediction market order
[**listCrossexPredictionOpenOrders**](CrossExPredictionApi.md#listCrossexPredictionOpenOrders) | **GET** /crossex/prediction/open_orders | List open prediction market orders
[**listCrossexPredictionPositions**](CrossExPredictionApi.md#listCrossexPredictionPositions) | **GET** /crossex/prediction/positions | List current prediction market positions
[**listCrossexPredictionHistoryOrders**](CrossExPredictionApi.md#listCrossexPredictionHistoryOrders) | **GET** /crossex/prediction/history_orders | List historical prediction market orders
[**listCrossexPredictionHistoryTrades**](CrossExPredictionApi.md#listCrossexPredictionHistoryTrades) | **GET** /crossex/prediction/history_trades | List prediction market trades
[**listCrossexPredictionHistoryPositions**](CrossExPredictionApi.md#listCrossexPredictionHistoryPositions) | **GET** /crossex/prediction/history_positions | List historical prediction market positions
[**listCrossexFundAccountBook**](CrossExPredictionApi.md#listCrossexFundAccountBook) | **GET** /crossex/fund_account_book | List prediction market account entries


## listCrossexPredictionRuleSymbols

> Promise<{ response: http.IncomingMessage; body: Array<CrossexPredictionSymbolInfo>; }> listCrossexPredictionRuleSymbols(opts)

List prediction market trading rules

Returns the market question, outcome names, asset IDs, trading increments, and minimum order requirements. Use the full symbol returned here when placing an order. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const opts = {
  'symbols': "POLYMARKET_123456" // string | Comma-separated list of market symbols. Omit this parameter to return all markets.
};
api.listCrossexPredictionRuleSymbols(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Comma-separated list of market symbols. Omit this parameter to return all markets. | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: Array<CrossexPredictionSymbolInfo>; }> [CrossexPredictionSymbolInfo](CrossexPredictionSymbolInfo.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## getCrossexFundAccount

> Promise<{ response: http.IncomingMessage; body: CrossexFundAccount; }> getCrossexFundAccount()

Get prediction market account balances

Returns the total and available balances for each currency in the current account. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
api.getCrossexFundAccount()
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters

This endpoint does not need any parameter.

### Return type

Promise<{ response: AxiosResponse; body: CrossexFundAccount; }> [CrossexFundAccount](CrossexFundAccount.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## createCrossexPredictionOrder

> Promise<{ response: http.IncomingMessage; body: CrossexOrderActionResponse; }> createCrossexPredictionOrder(crossexPredictionOrderRequest)

Place a prediction market order

For a limit order, specify qty and price. The order value must be at least min_notional. For a market buy, specify the USDC amount in quote_qty. For a market sell, specify the number of shares in qty. After receiving the order ID, query the order to check its fill status. Rate limit: 100 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const crossexPredictionOrderRequest = new CrossexPredictionOrderRequest(); // CrossexPredictionOrderRequest | 
api.createCrossexPredictionOrder(crossexPredictionOrderRequest)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossexPredictionOrderRequest** | [**CrossexPredictionOrderRequest**](CrossexPredictionOrderRequest.md)|  | 

### Return type

Promise<{ response: AxiosResponse; body: CrossexOrderActionResponse; }> [CrossexOrderActionResponse](CrossexOrderActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

## getCrossexPredictionOrder

> Promise<{ response: http.IncomingMessage; body: CrossexPredictionOrder; }> getCrossexPredictionOrder(orderId)

Get a prediction market order

Look up an open or historical order by system or client order ID. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const orderId = "orderId_example"; // string | System order ID or client order ID (text)
api.getCrossexPredictionOrder(orderId)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **string**| System order ID or client order ID (text) | [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: CrossexPredictionOrder; }> [CrossexPredictionOrder](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## cancelCrossexPredictionOrder

> Promise<{ response: http.IncomingMessage; body: CrossexOrderActionResponse; }> cancelCrossexPredictionOrder(orderId)

Cancel a prediction market order

Cancel an order that has not reached a final state. After the cancellation request is accepted, query the order to confirm its final status. Rate limit: 100 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const orderId = "orderId_example"; // string | System order ID or client order ID (text)
api.cancelCrossexPredictionOrder(orderId)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **orderId** | **string**| System order ID or client order ID (text) | [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: CrossexOrderActionResponse; }> [CrossexOrderActionResponse](CrossexOrderActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listCrossexPredictionOpenOrders

> Promise<{ response: http.IncomingMessage; body: Array<CrossexPredictionOrder>; }> listCrossexPredictionOpenOrders(opts)

List open prediction market orders

Returns orders that have not reached a final state. Filter by market or exchange. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const opts = {
  'symbol': "symbol_example", // string | Market symbol, such as POLYMARKET_123456
  'exchangeType': "exchangeType_example" // string | Exchange, such as POLYMARKET
};
api.listCrossexPredictionOpenOrders(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] [default to undefined]
 **exchangeType** | **string**| Exchange, such as POLYMARKET | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: Array<CrossexPredictionOrder>; }> [CrossexPredictionOrder](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listCrossexPredictionPositions

> Promise<{ response: http.IncomingMessage; body: Array<CrossexPredictionPosition>; }> listCrossexPredictionPositions(opts)

List current prediction market positions

Returns only positions with a positive share balance, newest first by creation time. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const opts = {
  'symbol': "symbol_example", // string | Market symbol, such as POLYMARKET_123456
  'exchangeType': "exchangeType_example" // string | Exchange, such as POLYMARKET
};
api.listCrossexPredictionPositions(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] [default to undefined]
 **exchangeType** | **string**| Exchange, such as POLYMARKET | [optional] [default to undefined]

### Return type

Promise<{ response: AxiosResponse; body: Array<CrossexPredictionPosition>; }> [CrossexPredictionPosition](CrossexPredictionPosition.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listCrossexPredictionHistoryOrders

> Promise<{ response: http.IncomingMessage; body: Array<CrossexPredictionOrder>; }> listCrossexPredictionHistoryOrders(opts)

List historical prediction market orders

All supplied filters apply together. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const opts = {
  'symbol': "symbol_example", // string | Market symbol, such as POLYMARKET_123456
  'orderId': BigInt('56'), // number | System order ID
  'text': "text_example", // string | User-defined Order ID
  'attributes': "attributes_example", // string | Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order.
  'from': BigInt('56'), // number | Start timestamp in milliseconds, inclusive
  'to': BigInt('56'), // number | End timestamp in milliseconds, inclusive
  'page': 1, // number | Page number, starting from 1
  'limit': 100 // number | Records per page
};
api.listCrossexPredictionHistoryOrders(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] [default to undefined]
 **orderId** | **number &#124; bigint**| System order ID | [optional] [default to undefined]
 **text** | **string**| User-defined Order ID | [optional] [default to undefined]
 **attributes** | **string**| Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order. | [optional] [default to undefined]
 **from** | **number &#124; bigint**| Start timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **to** | **number &#124; bigint**| End timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **page** | **number**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **number**| Records per page | [optional] [default to 100]

### Return type

Promise<{ response: AxiosResponse; body: Array<CrossexPredictionOrder>; }> [CrossexPredictionOrder](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listCrossexPredictionHistoryTrades

> Promise<{ response: http.IncomingMessage; body: Array<CrossexPredictionTransaction>; }> listCrossexPredictionHistoryTrades(opts)

List prediction market trades

Returns the price, number of shares, fee, and realized PnL for each fill. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const opts = {
  'symbol': "symbol_example", // string | Market symbol, such as POLYMARKET_123456
  'orderId': BigInt('56'), // number | System order ID
  'from': BigInt('56'), // number | Start timestamp in milliseconds, inclusive
  'to': BigInt('56'), // number | End timestamp in milliseconds, inclusive
  'page': 1, // number | Page number, starting from 1
  'limit': 100 // number | Records per page
};
api.listCrossexPredictionHistoryTrades(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] [default to undefined]
 **orderId** | **number &#124; bigint**| System order ID | [optional] [default to undefined]
 **from** | **number &#124; bigint**| Start timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **to** | **number &#124; bigint**| End timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **page** | **number**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **number**| Records per page | [optional] [default to 100]

### Return type

Promise<{ response: AxiosResponse; body: Array<CrossexPredictionTransaction>; }> [CrossexPredictionTransaction](CrossexPredictionTransaction.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listCrossexPredictionHistoryPositions

> Promise<{ response: http.IncomingMessage; body: Array<CrossexPredictionPositionHistory>; }> listCrossexPredictionHistoryPositions(opts)

List historical prediction market positions

Returns records of partial and full position closures. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const opts = {
  'symbol': "symbol_example", // string | Market symbol, such as POLYMARKET_123456
  'from': BigInt('56'), // number | Start timestamp in milliseconds, inclusive
  'to': BigInt('56'), // number | End timestamp in milliseconds, inclusive
  'page': 1, // number | Page number, starting from 1
  'limit': 100 // number | Records per page
};
api.listCrossexPredictionHistoryPositions(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional] [default to undefined]
 **from** | **number &#124; bigint**| Start timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **to** | **number &#124; bigint**| End timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **page** | **number**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **number**| Records per page | [optional] [default to 100]

### Return type

Promise<{ response: AxiosResponse; body: Array<CrossexPredictionPositionHistory>; }> [CrossexPredictionPositionHistory](CrossexPredictionPositionHistory.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

## listCrossexFundAccountBook

> Promise<{ response: http.IncomingMessage; body: Array<CrossexFundAccountBook>; }> listCrossexFundAccountBook(opts)

List prediction market account entries

Returns the balance change and resulting balance for each entry. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```typescript
const GateApi = require('gate-api');
const client = new GateApi.ApiClient();
// uncomment the next line to change base path
// client.basePath = "https://some-other-host"
// Configure Gate APIv4 key authentication:
client.setApiKeySecret("YOUR_API_KEY", "YOUR_API_SECRET");

const api = new GateApi.CrossExPredictionApi(client);
const opts = {
  'coin': "coin_example", // string | Currency, such as USDC
  'statementType': "statementType_example", // string | Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries.
  'from': BigInt('56'), // number | Start timestamp in milliseconds, inclusive
  'to': BigInt('56'), // number | End timestamp in milliseconds, inclusive
  'page': 1, // number | Page number, starting from 1
  'limit': 100 // number | Records per page
};
api.listCrossexFundAccountBook(opts)
   .then(value => console.log('API called successfully. Returned data: ', value.body),
         error => console.error(error));
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **string**| Currency, such as USDC | [optional] [default to undefined]
 **statementType** | **string**| Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries. | [optional] [default to undefined]
 **from** | **number &#124; bigint**| Start timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **to** | **number &#124; bigint**| End timestamp in milliseconds, inclusive | [optional] [default to undefined]
 **page** | **number**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **number**| Records per page | [optional] [default to 100]

### Return type

Promise<{ response: AxiosResponse; body: Array<CrossexFundAccountBook>; }> [CrossexFundAccountBook](CrossexFundAccountBook.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json
