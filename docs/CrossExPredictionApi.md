# gate_api.CrossExPredictionApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_crossex_prediction_rule_symbols**](CrossExPredictionApi.md#list_crossex_prediction_rule_symbols) | **GET** /crossex/prediction/rule/symbols | List prediction market trading rules
[**get_crossex_fund_account**](CrossExPredictionApi.md#get_crossex_fund_account) | **GET** /crossex/fund_accounts | Get prediction market account balances
[**create_crossex_prediction_order**](CrossExPredictionApi.md#create_crossex_prediction_order) | **POST** /crossex/prediction/orders | Place a prediction market order
[**get_crossex_prediction_order**](CrossExPredictionApi.md#get_crossex_prediction_order) | **GET** /crossex/prediction/orders/{order_id} | Get a prediction market order
[**cancel_crossex_prediction_order**](CrossExPredictionApi.md#cancel_crossex_prediction_order) | **DELETE** /crossex/prediction/orders/{order_id} | Cancel a prediction market order
[**list_crossex_prediction_open_orders**](CrossExPredictionApi.md#list_crossex_prediction_open_orders) | **GET** /crossex/prediction/open_orders | List open prediction market orders
[**list_crossex_prediction_positions**](CrossExPredictionApi.md#list_crossex_prediction_positions) | **GET** /crossex/prediction/positions | List current prediction market positions
[**list_crossex_prediction_history_orders**](CrossExPredictionApi.md#list_crossex_prediction_history_orders) | **GET** /crossex/prediction/history_orders | List historical prediction market orders
[**list_crossex_prediction_history_trades**](CrossExPredictionApi.md#list_crossex_prediction_history_trades) | **GET** /crossex/prediction/history_trades | List prediction market trades
[**list_crossex_prediction_history_positions**](CrossExPredictionApi.md#list_crossex_prediction_history_positions) | **GET** /crossex/prediction/history_positions | List historical prediction market positions
[**list_crossex_fund_account_book**](CrossExPredictionApi.md#list_crossex_fund_account_book) | **GET** /crossex/fund_account_book | List prediction market account entries


# **list_crossex_prediction_rule_symbols**
> list[CrossexPredictionSymbolInfo] list_crossex_prediction_rule_symbols(symbols=symbols)

List prediction market trading rules

Returns the market question, outcome names, asset IDs, trading increments, and minimum order requirements. Use the full symbol returned here when placing an order. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
symbols = 'POLYMARKET_123456' # str | Comma-separated list of market symbols. Omit this parameter to return all markets. (optional)

try:
    # List prediction market trading rules
    api_response = api_instance.list_crossex_prediction_rule_symbols(symbols=symbols)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->list_crossex_prediction_rule_symbols: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **str**| Comma-separated list of market symbols. Omit this parameter to return all markets. | [optional] 

### Return type

[**list[CrossexPredictionSymbolInfo]**](CrossexPredictionSymbolInfo.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_crossex_fund_account**
> CrossexFundAccount get_crossex_fund_account()

Get prediction market account balances

Returns the total and available balances for each currency in the current account. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)

try:
    # Get prediction market account balances
    api_response = api_instance.get_crossex_fund_account()
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->get_crossex_fund_account: %s\n" % e)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**CrossexFundAccount**](CrossexFundAccount.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_crossex_prediction_order**
> CrossexOrderActionResponse create_crossex_prediction_order(crossex_prediction_order_request)

Place a prediction market order

For a limit order, specify qty and price. The order value must be at least min_notional. For a market buy, specify the USDC amount in quote_qty. For a market sell, specify the number of shares in qty. After receiving the order ID, query the order to check its fill status. Rate limit: 100 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
crossex_prediction_order_request = gate_api.CrossexPredictionOrderRequest() # CrossexPredictionOrderRequest | 

try:
    # Place a prediction market order
    api_response = api_instance.create_crossex_prediction_order(crossex_prediction_order_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->create_crossex_prediction_order: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_prediction_order_request** | [**CrossexPredictionOrderRequest**](CrossexPredictionOrderRequest.md)|  | 

### Return type

[**CrossexOrderActionResponse**](CrossexOrderActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Request accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_crossex_prediction_order**
> CrossexPredictionOrder get_crossex_prediction_order(order_id)

Get a prediction market order

Look up an open or historical order by system or client order ID. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
order_id = 'order_id_example' # str | System order ID or client order ID (text)

try:
    # Get a prediction market order
    api_response = api_instance.get_crossex_prediction_order(order_id)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->get_crossex_prediction_order: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| System order ID or client order ID (text) | 

### Return type

[**CrossexPredictionOrder**](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_crossex_prediction_order**
> CrossexOrderActionResponse cancel_crossex_prediction_order(order_id)

Cancel a prediction market order

Cancel an order that has not reached a final state. After the cancellation request is accepted, query the order to confirm its final status. Rate limit: 100 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
order_id = 'order_id_example' # str | System order ID or client order ID (text)

try:
    # Cancel a prediction market order
    api_response = api_instance.cancel_crossex_prediction_order(order_id)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->cancel_crossex_prediction_order: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| System order ID or client order ID (text) | 

### Return type

[**CrossexOrderActionResponse**](CrossexOrderActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Request accepted |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_crossex_prediction_open_orders**
> list[CrossexPredictionOrder] list_crossex_prediction_open_orders(symbol=symbol, exchange_type=exchange_type)

List open prediction market orders

Returns orders that have not reached a final state. Filter by market or exchange. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
symbol = 'symbol_example' # str | Market symbol, such as POLYMARKET_123456 (optional)
exchange_type = 'exchange_type_example' # str | Exchange, such as POLYMARKET (optional)

try:
    # List open prediction market orders
    api_response = api_instance.list_crossex_prediction_open_orders(symbol=symbol, exchange_type=exchange_type)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->list_crossex_prediction_open_orders: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **str**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **exchange_type** | **str**| Exchange, such as POLYMARKET | [optional] 

### Return type

[**list[CrossexPredictionOrder]**](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_crossex_prediction_positions**
> list[CrossexPredictionPosition] list_crossex_prediction_positions(symbol=symbol, exchange_type=exchange_type)

List current prediction market positions

Returns only positions with a positive share balance, newest first by creation time. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
symbol = 'symbol_example' # str | Market symbol, such as POLYMARKET_123456 (optional)
exchange_type = 'exchange_type_example' # str | Exchange, such as POLYMARKET (optional)

try:
    # List current prediction market positions
    api_response = api_instance.list_crossex_prediction_positions(symbol=symbol, exchange_type=exchange_type)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->list_crossex_prediction_positions: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **str**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **exchange_type** | **str**| Exchange, such as POLYMARKET | [optional] 

### Return type

[**list[CrossexPredictionPosition]**](CrossexPredictionPosition.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_crossex_prediction_history_orders**
> list[CrossexPredictionOrder] list_crossex_prediction_history_orders(symbol=symbol, order_id=order_id, text=text, attributes=attributes, _from=_from, to=to, page=page, limit=limit)

List historical prediction market orders

All supplied filters apply together. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
symbol = 'symbol_example' # str | Market symbol, such as POLYMARKET_123456 (optional)
order_id = 56 # int | System order ID (optional)
text = 'text_example' # str | User-defined Order ID (optional)
attributes = 'attributes_example' # str | Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order. (optional)
_from = 56 # int | Start timestamp in milliseconds, inclusive (optional)
to = 56 # int | End timestamp in milliseconds, inclusive (optional)
page = 1 # int | Page number, starting from 1 (optional) (default to 1)
limit = 100 # int | Records per page (optional) (default to 100)

try:
    # List historical prediction market orders
    api_response = api_instance.list_crossex_prediction_history_orders(symbol=symbol, order_id=order_id, text=text, attributes=attributes, _from=_from, to=to, page=page, limit=limit)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->list_crossex_prediction_history_orders: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **str**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **order_id** | **int**| System order ID | [optional] 
 **text** | **str**| User-defined Order ID | [optional] 
 **attributes** | **str**| Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order. | [optional] 
 **_from** | **int**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**list[CrossexPredictionOrder]**](CrossexPredictionOrder.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_crossex_prediction_history_trades**
> list[CrossexPredictionTransaction] list_crossex_prediction_history_trades(symbol=symbol, order_id=order_id, _from=_from, to=to, page=page, limit=limit)

List prediction market trades

Returns the price, number of shares, fee, and realized PnL for each fill. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
symbol = 'symbol_example' # str | Market symbol, such as POLYMARKET_123456 (optional)
order_id = 56 # int | System order ID (optional)
_from = 56 # int | Start timestamp in milliseconds, inclusive (optional)
to = 56 # int | End timestamp in milliseconds, inclusive (optional)
page = 1 # int | Page number, starting from 1 (optional) (default to 1)
limit = 100 # int | Records per page (optional) (default to 100)

try:
    # List prediction market trades
    api_response = api_instance.list_crossex_prediction_history_trades(symbol=symbol, order_id=order_id, _from=_from, to=to, page=page, limit=limit)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->list_crossex_prediction_history_trades: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **str**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **order_id** | **int**| System order ID | [optional] 
 **_from** | **int**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**list[CrossexPredictionTransaction]**](CrossexPredictionTransaction.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_crossex_prediction_history_positions**
> list[CrossexPredictionPositionHistory] list_crossex_prediction_history_positions(symbol=symbol, _from=_from, to=to, page=page, limit=limit)

List historical prediction market positions

Returns records of partial and full position closures. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
symbol = 'symbol_example' # str | Market symbol, such as POLYMARKET_123456 (optional)
_from = 56 # int | Start timestamp in milliseconds, inclusive (optional)
to = 56 # int | End timestamp in milliseconds, inclusive (optional)
page = 1 # int | Page number, starting from 1 (optional) (default to 1)
limit = 100 # int | Records per page (optional) (default to 100)

try:
    # List historical prediction market positions
    api_response = api_instance.list_crossex_prediction_history_positions(symbol=symbol, _from=_from, to=to, page=page, limit=limit)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->list_crossex_prediction_history_positions: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **str**| Market symbol, such as POLYMARKET_123456 | [optional] 
 **_from** | **int**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**list[CrossexPredictionPositionHistory]**](CrossexPredictionPositionHistory.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_crossex_fund_account_book**
> list[CrossexFundAccountBook] list_crossex_fund_account_book(coin=coin, statement_type=statement_type, _from=_from, to=to, page=page, limit=limit)

List prediction market account entries

Returns the balance change and resulting balance for each entry. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

* Api Key Authentication (apiv4):
```python
from __future__ import print_function
import gate_api
from gate_api.exceptions import ApiException, GateApiException
# Defining the host is optional and defaults to https://api.gateio.ws/api/v4
# See configuration.py for a list of all supported configuration parameters.
# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure APIv4 key authorization
configuration = gate_api.Configuration(
    host = "https://api.gateio.ws/api/v4",
    key = "YOU_API_KEY",
    secret = "YOUR_API_SECRET"
)

api_client = gate_api.ApiClient(configuration)
# Create an instance of the API class
api_instance = gate_api.CrossExPredictionApi(api_client)
coin = 'coin_example' # str | Currency, such as USDC (optional)
statement_type = 'statement_type_example' # str | Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries. (optional)
_from = 56 # int | Start timestamp in milliseconds, inclusive (optional)
to = 56 # int | End timestamp in milliseconds, inclusive (optional)
page = 1 # int | Page number, starting from 1 (optional) (default to 1)
limit = 100 # int | Records per page (optional) (default to 100)

try:
    # List prediction market account entries
    api_response = api_instance.list_crossex_fund_account_book(coin=coin, statement_type=statement_type, _from=_from, to=to, page=page, limit=limit)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling CrossExPredictionApi->list_crossex_fund_account_book: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **str**| Currency, such as USDC | [optional] 
 **statement_type** | **str**| Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries. | [optional] 
 **_from** | **int**| Start timestamp in milliseconds, inclusive | [optional] 
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional] 
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**list[CrossexFundAccountBook]**](CrossexFundAccountBook.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Query successful |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

