# gate_api.OTCApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_otc_quote**](OTCApi.md#create_otc_quote) | **POST** /otc/quote | Fiat and stablecoin quote
[**create_otc_order**](OTCApi.md#create_otc_order) | **POST** /otc/order/create | Create fiat order
[**create_stable_coin_order**](OTCApi.md#create_stable_coin_order) | **POST** /otc/stable_coin/order/create | Create stablecoin order
[**get_bank_list_inner_path**](OTCApi.md#get_bank_list_inner_path) | **GET** /otc/bank/list | Get user bank card list
[**create_otc_bank**](OTCApi.md#create_otc_bank) | **POST** /otc/bank/create | Create bank card
[**delete_otc_bank**](OTCApi.md#delete_otc_bank) | **POST** /otc/bank/delete | Delete bank card
[**set_default_otc_bank**](OTCApi.md#set_default_otc_bank) | **POST** /otc/bank/set_default | Set default bank card
[**get_otc_bank_supplement_checklist**](OTCApi.md#get_otc_bank_supplement_checklist) | **GET** /otc/bank/bank_supplement_checklist | Query the checklist of materials to supplement for a bank card
[**submit_otc_bank_personal_supplement**](OTCApi.md#submit_otc_bank_personal_supplement) | **POST** /otc/bank/personal/bank_supplement | Submit Bank Card Supplement Materials (Personal)
[**submit_otc_bank_enterprise_supplement**](OTCApi.md#submit_otc_bank_enterprise_supplement) | **POST** /otc/bank/enterprise/bank_supplement | Submit Bank Card Supplement Materials (Enterprise)
[**get_otc_bank_requirements**](OTCApi.md#get_otc_bank_requirements) | **GET** /otc/bank/requirements | Query bank compliance requirements and quota
[**get_otc_bank_detail**](OTCApi.md#get_otc_bank_detail) | **GET** /otc/bank/detail | Query bank details and categorized materials
[**get_otc_bank_supplement_summary**](OTCApi.md#get_otc_bank_supplement_summary) | **GET** /otc/bank/supplement_summary | Query pending bank supplementation
[**submit_otc_bank_compliance_supplement**](OTCApi.md#submit_otc_bank_compliance_supplement) | **POST** /otc/bank/supplement | Submit bank compliance supplementation
[**resubmit_otc_bank**](OTCApi.md#resubmit_otc_bank) | **POST** /otc/bank/resubmit | Resubmit a rejected bank application
[**create_otc_upload_pre_upload**](OTCApi.md#create_otc_upload_pre_upload) | **POST** /otc/upload/pre_upload | Pre-upload file (temporary bucket)
[**mark_otc_order_paid**](OTCApi.md#mark_otc_order_paid) | **POST** /otc/order/paid | Mark fiat order as paid (deposit confirmation)
[**cancel_otc_order**](OTCApi.md#cancel_otc_order) | **POST** /otc/order/cancel | Fiat order cancellation
[**list_otc_orders**](OTCApi.md#list_otc_orders) | **GET** /otc/order/list | Fiat order list
[**list_stable_coin_orders**](OTCApi.md#list_stable_coin_orders) | **GET** /otc/stable_coin/order/list | Stablecoin order list
[**get_stable_coin_order_detail**](OTCApi.md#get_stable_coin_order_detail) | **GET** /otc/stable_coin/order/detail | Stablecoin order details
[**get_otc_order_detail**](OTCApi.md#get_otc_order_detail) | **GET** /otc/order/detail | Fiat order details


# **create_otc_quote**
> OtcQuoteResponse create_otc_quote(otc_quote_request)

Fiat and stablecoin quote

Get a fiat or stablecoin quote. Supports PAY and GET. When Global compliance is enabled, a fiat quote checks the bank account only if create_quote_token=1 and the settlement method requires a bank account. If bank_id is omitted or set to 0, the server may check the default bank account it selects.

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
api_instance = gate_api.OTCApi(api_client)
otc_quote_request = gate_api.OtcQuoteRequest() # OtcQuoteRequest | 

try:
    # Fiat and stablecoin quote
    api_response = api_instance.create_otc_quote(otc_quote_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->create_otc_quote: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_quote_request** | [**OtcQuoteRequest**](OtcQuoteRequest.md)|  | 

### Return type

[**OtcQuoteResponse**](OtcQuoteResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Bank checks may return 71101803, 71101804 or 71101805. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_otc_order**
> OtcOrderCreateResponse create_otc_order(otc_order_request)

Create fiat order

Create a fiat order. Use BUY for deposits and SELL for withdrawals. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. If FX confirmation times out, look up the order using the original ID. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`. Bank eligibility is checked again when required. If the account has been replaced and the bank details are unchanged, you can still use the previous ID. Otherwise, select the account again and request a new quote.

### Example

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
api_instance = gate_api.OTCApi(api_client)

try:
    # Create fiat order
    api_response = api_instance.create_otc_order(gate_api.OtcOrderRequest(type="BUY", side="FIAT", crypto_currency="USDT", fiat_currency="USD", crypto_amount="299700", fiat_amount="300000", bank_id="2", quote_token="YOUR_QUOTE_TOKEN", merchant_order_id="FIAT-265"))
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->create_otc_order: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_order_request** | [**OtcOrderRequest**](OtcOrderRequest.md)|  | 

### Return type

[**OtcOrderCreateResponse**](OtcOrderCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Bank checks may return 71101803, 71101804 or 71101805. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_stable_coin_order**
> OtcStableCoinOrderCreateResponse create_stable_coin_order(otc_stable_coin_order_request)

Create stablecoin order

Create a stablecoin order. All request body fields except `promotion_code` and `merchant_order_id` are required. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`.

### Example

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
api_instance = gate_api.OTCApi(api_client)

try:
    # Create stablecoin order
    api_response = api_instance.create_stable_coin_order(gate_api.OtcStableCoinOrderRequest(pay_coin="USDT", get_coin="USDC", pay_amount="1000", get_amount="999", side="PAY", quote_token="YOUR_QUOTE_TOKEN", merchant_order_id="SC-82"))
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->create_stable_coin_order: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_stable_coin_order_request** | [**OtcStableCoinOrderRequest**](OtcStableCoinOrderRequest.md)|  | 

### Return type

[**OtcStableCoinOrderCreateResponse**](OtcStableCoinOrderCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Stablecoin order created successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_bank_list_inner_path**
> OtcBankListResponse get_bank_list_inner_path(iban=iban, bank_name=bank_name, is_same_name_account=is_same_name_account)

Get user bank card list

List the bank cards you can select when placing an order. The list includes review status, available actions and limits. Query the bank account details to view attachments. Filter by full IBAN or bank name. If you specify both, a card must match both filters. Blank values are ignored. If no cards match, `data.lists` is an empty array. Use `is_same_name_account` to filter by whether the account holder name matches. **Default card**: The `is_default` field identifies the default card (1). No separate call to the deprecated default card endpoint is needed.

### Example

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
api_instance = gate_api.OTCApi(api_client)

try:
    # Get user bank card list
    api_response = api_instance.get_bank_list_inner_path(iban="GB82 WEST 12345698765432", bank_name="example")
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->get_bank_list_inner_path: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **iban** | **str**| Full IBAN, up to 128 bytes. Matching ignores whitespace and case. | [optional] 
 **bank_name** | **str**| Bank name substring, up to 255 characters. Matching ignores case and leading or trailing whitespace. | [optional] 
 **is_same_name_account** | **int**| 0&#x3D;non-same-name only; 1&#x3D;same-name only; omitted&#x3D;all. | [optional] 

### Return type

[**OtcBankListResponse**](OtcBankListResponse.md)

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

# **create_otc_bank**
> OtcBankCreateResponse create_otc_bank(bank_account_name, bank_name, bank_country, bank_address, iban, swift, remittance_line_number=remittance_line_number, agent_bank_name=agent_bank_name, agent_bank_swift=agent_bank_swift, documentation_file=documentation_file, documentation_file_key=documentation_file_key, file_type=file_type, request_id=request_id, material_schema_version=material_schema_version, bank_materials=bank_materials, binding_reason=binding_reason, withdrawal_relationship=withdrawal_relationship, agreement_version=agreement_version, agreement_accepted=agreement_accepted)

Create bank card

Same-name accounts require proof of account opening and statements for the last three months. API linking requires no proof of address or liveness check. Omit agreement fields when the placeholder requires no confirmation.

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
api_instance = gate_api.OTCApi(api_client)
bank_account_name = 'bank_account_name_example' # str | Bank account holder name in plain UTF-8.
bank_name = 'bank_name_example' # str | 
bank_country = 'bank_country_example' # str | 
bank_address = 'bank_address_example' # str | 
iban = 'iban_example' # str | 
swift = 'swift_example' # str | 
remittance_line_number = 'remittance_line_number_example' # str |  (optional)
agent_bank_name = 'agent_bank_name_example' # str |  (optional)
agent_bank_swift = 'agent_bank_swift_example' # str |  (optional)
documentation_file = 'documentation_file_example' # str | Multipart direct upload; mutually exclusive with documentation_file_key (optional)
documentation_file_key = 'documentation_file_key_example' # str | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) (optional)
file_type = 'file_type_example' # str | Required when using documentation_file_key; plaintext MIME or its base64 (optional)
request_id = 'request_id_example' # str | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. (optional)
material_schema_version = 56 # int | 2=categorized material schema. (optional)
bank_materials = 'bank_materials_example' # str | JSON object text containing categorized key/file_type references. An empty object does not clear all categories. (optional)
binding_reason = 'binding_reason_example' # str | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. (optional)
withdrawal_relationship = 'withdrawal_relationship_example' # str | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. (optional)
agreement_version = 'agreement_version_example' # str | Send agreement.version only when requires_confirmation=true. (optional)
agreement_accepted = True # bool | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. (optional)

try:
    # Create bank card
    api_response = api_instance.create_otc_bank(bank_account_name, bank_name, bank_country, bank_address, iban, swift, remittance_line_number=remittance_line_number, agent_bank_name=agent_bank_name, agent_bank_swift=agent_bank_swift, documentation_file=documentation_file, documentation_file_key=documentation_file_key, file_type=file_type, request_id=request_id, material_schema_version=material_schema_version, bank_materials=bank_materials, binding_reason=binding_reason, withdrawal_relationship=withdrawal_relationship, agreement_version=agreement_version, agreement_accepted=agreement_accepted)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->create_otc_bank: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_account_name** | **str**| Bank account holder name in plain UTF-8. | 
 **bank_name** | **str**|  | 
 **bank_country** | **str**|  | 
 **bank_address** | **str**|  | 
 **iban** | **str**|  | 
 **swift** | **str**|  | 
 **remittance_line_number** | **str**|  | [optional] 
 **agent_bank_name** | **str**|  | [optional] 
 **agent_bank_swift** | **str**|  | [optional] 
 **documentation_file** | **str**| Multipart direct upload; mutually exclusive with documentation_file_key | [optional] 
 **documentation_file_key** | **str**| Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional] 
 **file_type** | **str**| Required when using documentation_file_key; plaintext MIME or its base64 | [optional] 
 **request_id** | **str**| Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] 
 **material_schema_version** | **int**| 2&#x3D;categorized material schema. | [optional] 
 **bank_materials** | **str**| JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional] 
 **binding_reason** | **str**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
 **withdrawal_relationship** | **str**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
 **agreement_version** | **str**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
 **agreement_accepted** | **bool**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

### Return type

[**OtcBankCreateResponse**](OtcBankCreateResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Limit errors return 71101801 or 71101802. Unsupported bank regions return 71101806. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_otc_bank**
> OtcActionResponse delete_otc_bank(otc_bank_id_request)

Delete bank card

Delete a bank account when permitted, including the default account.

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
api_instance = gate_api.OTCApi(api_client)
otc_bank_id_request = gate_api.OtcBankIdRequest() # OtcBankIdRequest | 

try:
    # Delete bank card
    api_response = api_instance.delete_otc_bank(otc_bank_id_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->delete_otc_bank: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_id_request** | [**OtcBankIdRequest**](OtcBankIdRequest.md)|  | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Deleting a replaced account returns 71101805. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_default_otc_bank**
> OtcActionResponse set_default_otc_bank(otc_bank_id_request)

Set default bank card

Set a bank account as the default if allowed_actions includes set_default.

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
api_instance = gate_api.OTCApi(api_client)
otc_bank_id_request = gate_api.OtcBankIdRequest() # OtcBankIdRequest | 

try:
    # Set default bank card
    api_response = api_instance.set_default_otc_bank(otc_bank_id_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->set_default_otc_bank: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_id_request** | [**OtcBankIdRequest**](OtcBankIdRequest.md)|  | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Set successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_otc_bank_supplement_checklist**
> OtcBankSupplementChecklistResponse get_otc_bank_supplement_checklist(bank_id, supplement_type=supplement_type)

Query the checklist of materials to supplement for a bank card

Get the required documents by original bank_id. Use user_type to select the personal or enterprise endpoint.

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
api_instance = gate_api.OTCApi(api_client)
bank_id = 'bank_id_example' # str | ID of the original bank account, from the id field in the bank account list.
supplement_type = 'supplement_type_example' # str |  (optional)

try:
    # Query the checklist of materials to supplement for a bank card
    api_response = api_instance.get_otc_bank_supplement_checklist(bank_id, supplement_type=supplement_type)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->get_otc_bank_supplement_checklist: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **str**| ID of the original bank account, from the id field in the bank account list. | 
 **supplement_type** | **str**|  | [optional] 

### Return type

[**OtcBankSupplementChecklistResponse**](OtcBankSupplementChecklistResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_otc_bank_personal_supplement**
> OtcActionResponse submit_otc_bank_personal_supplement(bank_id, id_document_front=id_document_front, id_document_back=id_document_back, address_proof=address_proof, relationship_proof=relationship_proof, supplement_type=supplement_type, request_id=request_id, material_schema_version=material_schema_version, binding_reason=binding_reason, withdrawal_relationship=withdrawal_relationship, agreement_version=agreement_version, agreement_accepted=agreement_accepted, bank_materials=bank_materials)

Submit Bank Card Supplement Materials (Personal)

Submit documents for a personal bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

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
api_instance = gate_api.OTCApi(api_client)
bank_id = 'bank_id_example' # str | 
id_document_front = 'id_document_front_example' # str | ID document front-side file content (multipart file field, binary/Base64) (optional)
id_document_back = 'id_document_back_example' # str | ID document back-side file content (multipart file field, binary/Base64) (optional)
address_proof = 'address_proof_example' # str | Proof-of-address file content (multipart file field, binary/Base64) (optional)
relationship_proof = 'relationship_proof_example' # str | Optional. JSON string of relationship_proof. (optional)
supplement_type = 'supplement_type_example' # str | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. (optional)
request_id = 'request_id_example' # str | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. (optional)
material_schema_version = 56 # int | 2=categorized material schema. (optional)
binding_reason = 'binding_reason_example' # str | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. (optional)
withdrawal_relationship = 'withdrawal_relationship_example' # str | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. (optional)
agreement_version = 'agreement_version_example' # str | Send agreement.version only when requires_confirmation=true. (optional)
agreement_accepted = True # bool | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. (optional)
bank_materials = 'bank_materials_example' # str | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. (optional)

try:
    # Submit Bank Card Supplement Materials (Personal)
    api_response = api_instance.submit_otc_bank_personal_supplement(bank_id, id_document_front=id_document_front, id_document_back=id_document_back, address_proof=address_proof, relationship_proof=relationship_proof, supplement_type=supplement_type, request_id=request_id, material_schema_version=material_schema_version, binding_reason=binding_reason, withdrawal_relationship=withdrawal_relationship, agreement_version=agreement_version, agreement_accepted=agreement_accepted, bank_materials=bank_materials)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->submit_otc_bank_personal_supplement: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **str**|  | 
 **id_document_front** | **str**| ID document front-side file content (multipart file field, binary/Base64) | [optional] 
 **id_document_back** | **str**| ID document back-side file content (multipart file field, binary/Base64) | [optional] 
 **address_proof** | **str**| Proof-of-address file content (multipart file field, binary/Base64) | [optional] 
 **relationship_proof** | **str**| Optional. JSON string of relationship_proof. | [optional] 
 **supplement_type** | **str**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 
 **request_id** | **str**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
 **material_schema_version** | **int**| 2&#x3D;categorized material schema. | [optional] 
 **binding_reason** | **str**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
 **withdrawal_relationship** | **str**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
 **agreement_version** | **str**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
 **agreement_accepted** | **bool**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
 **bank_materials** | **str**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_otc_bank_enterprise_supplement**
> OtcActionResponse submit_otc_bank_enterprise_supplement(bank_id, uid=uid, certificate=certificate, share_holders=share_holders, passport=passport, share_holding_structure=share_holding_structure, funds_statement=funds_statement, additional=additional, relationship_proof=relationship_proof, supplement_type=supplement_type, request_id=request_id, material_schema_version=material_schema_version, binding_reason=binding_reason, withdrawal_relationship=withdrawal_relationship, agreement_version=agreement_version, agreement_accepted=agreement_accepted, bank_materials=bank_materials)

Submit Bank Card Supplement Materials (Enterprise)

Submit documents for an enterprise bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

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
api_instance = gate_api.OTCApi(api_client)
bank_id = 'bank_id_example' # str | 
uid = 'uid_example' # str |  (optional)
certificate = 'certificate_example' # str | Business license / registration certificate file content (multipart file field, binary/Base64) (optional)
share_holders = 'share_holders_example' # str | Register of shareholders file content (multipart file field, binary/Base64) (optional)
passport = 'passport_example' # str | Legal representative / shareholder passport file content (multipart file field, binary/Base64) (optional)
share_holding_structure = 'share_holding_structure_example' # str | Ownership structure chart file content (multipart file field, binary/Base64) (optional)
funds_statement = 'funds_statement_example' # str | Proof-of-funds file content (multipart file field, binary/Base64, optional) (optional)
additional = 'additional_example' # str | Other supplementary material file content (multipart file field, binary/Base64, optional) (optional)
relationship_proof = 'relationship_proof_example' # str | Optional. JSON string of relationship_proof. (optional)
supplement_type = 'supplement_type_example' # str | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. (optional)
request_id = 'request_id_example' # str | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. (optional)
material_schema_version = 56 # int | 2=categorized material schema. (optional)
binding_reason = 'binding_reason_example' # str | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. (optional)
withdrawal_relationship = 'withdrawal_relationship_example' # str | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. (optional)
agreement_version = 'agreement_version_example' # str | Send agreement.version only when requires_confirmation=true. (optional)
agreement_accepted = True # bool | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. (optional)
bank_materials = 'bank_materials_example' # str | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. (optional)

try:
    # Submit Bank Card Supplement Materials (Enterprise)
    api_response = api_instance.submit_otc_bank_enterprise_supplement(bank_id, uid=uid, certificate=certificate, share_holders=share_holders, passport=passport, share_holding_structure=share_holding_structure, funds_statement=funds_statement, additional=additional, relationship_proof=relationship_proof, supplement_type=supplement_type, request_id=request_id, material_schema_version=material_schema_version, binding_reason=binding_reason, withdrawal_relationship=withdrawal_relationship, agreement_version=agreement_version, agreement_accepted=agreement_accepted, bank_materials=bank_materials)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->submit_otc_bank_enterprise_supplement: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **str**|  | 
 **uid** | **str**|  | [optional] 
 **certificate** | **str**| Business license / registration certificate file content (multipart file field, binary/Base64) | [optional] 
 **share_holders** | **str**| Register of shareholders file content (multipart file field, binary/Base64) | [optional] 
 **passport** | **str**| Legal representative / shareholder passport file content (multipart file field, binary/Base64) | [optional] 
 **share_holding_structure** | **str**| Ownership structure chart file content (multipart file field, binary/Base64) | [optional] 
 **funds_statement** | **str**| Proof-of-funds file content (multipart file field, binary/Base64, optional) | [optional] 
 **additional** | **str**| Other supplementary material file content (multipart file field, binary/Base64, optional) | [optional] 
 **relationship_proof** | **str**| Optional. JSON string of relationship_proof. | [optional] 
 **supplement_type** | **str**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 
 **request_id** | **str**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
 **material_schema_version** | **int**| 2&#x3D;categorized material schema. | [optional] 
 **binding_reason** | **str**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
 **withdrawal_relationship** | **str**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
 **agreement_version** | **str**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
 **agreement_accepted** | **bool**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
 **bank_materials** | **str**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_otc_bank_requirements**
> OtcBankRequirementsResponse get_otc_bank_requirements(bank_id=bank_id, bank_account_name=bank_account_name)

Query bank compliance requirements and quota

When adding a bank account, first call this endpoint without parameters to check your quota. An empty data.items array at this step does not mean that no documents are required. Then pass the account holder name in plain UTF-8 text as bank_account_name to retrieve the required documents and agreement. To supplement an existing account, pass its bank_id to retrieve the documents already on file.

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
api_instance = gate_api.OTCApi(api_client)
bank_id = '1001' # str | Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account. (optional)
bank_account_name = 'bank_account_name_example' # str | Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id. (optional)

try:
    # Query bank compliance requirements and quota
    api_response = api_instance.get_otc_bank_requirements(bank_id=bank_id, bank_account_name=bank_account_name)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->get_otc_bank_requirements: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **str**| Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account. | [optional] 
 **bank_account_name** | **str**| Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id. | [optional] 

### Return type

[**OtcBankRequirementsResponse**](OtcBankRequirementsResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. New account limits return 71101801 or 71101802. Existing account queries remain available. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_otc_bank_detail**
> OtcBankDetailResponse get_otc_bank_detail(bank_id)

Query bank details and categorized materials

Get bank details and documents by category. Account fields are returned directly in data.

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
api_instance = gate_api.OTCApi(api_client)
bank_id = '1001' # str | ID of the bank account to retrieve, from the id field in the bank account list.

try:
    # Query bank details and categorized materials
    api_response = api_instance.get_otc_bank_detail(bank_id)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->get_otc_bank_detail: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **str**| ID of the bank account to retrieve, from the id field in the bank account list. | 

### Return type

[**OtcBankDetailResponse**](OtcBankDetailResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OTC business response. Inspect code; HTTP 200 does not imply business success. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_otc_bank_supplement_summary**
> OtcBankSupplementSummaryResponse get_otc_bank_supplement_summary()

Query pending bank supplementation

Get the count and deadline for bank accounts awaiting additional information from the user. Applications under review are excluded. Read data.has_pending only when code=0. A value of false means no records currently require additional information.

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
api_instance = gate_api.OTCApi(api_client)

try:
    # Query pending bank supplementation
    api_response = api_instance.get_otc_bank_supplement_summary()
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->get_otc_bank_supplement_summary: %s\n" % e)
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**OtcBankSupplementSummaryResponse**](OtcBankSupplementSummaryResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OTC business response. Inspect code; HTTP 200 does not imply business success. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **submit_otc_bank_compliance_supplement**
> OtcBankMutationResponse submit_otc_bank_compliance_supplement(otc_bank_supplement_request)

Submit bank compliance supplementation

Pass the original bank account ID as original_bank_id to submit supporting documents and explanations. You cannot change the bank details. The new account replaces the original one after both compliance and channel approval.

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
api_instance = gate_api.OTCApi(api_client)
otc_bank_supplement_request = gate_api.OtcBankSupplementRequest() # OtcBankSupplementRequest | 

try:
    # Submit bank compliance supplementation
    api_response = api_instance.submit_otc_bank_compliance_supplement(otc_bank_supplement_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->submit_otc_bank_compliance_supplement: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_supplement_request** | [**OtcBankSupplementRequest**](OtcBankSupplementRequest.md)|  | 

### Return type

[**OtcBankMutationResponse**](OtcBankMutationResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resubmit_otc_bank**
> OtcBankMutationResponse resubmit_otc_bank(otc_bank_resubmit_request)

Resubmit a rejected bank application

Pass the bank_id of the rejected application and the latest review_version. If a request for additional documents was rejected, use the ID of that rejected submission. Omit iban if the account number is unchanged. Otherwise, provide the full account number.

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
api_instance = gate_api.OTCApi(api_client)
otc_bank_resubmit_request = gate_api.OtcBankResubmitRequest() # OtcBankResubmitRequest | 

try:
    # Resubmit a rejected bank application
    api_response = api_instance.resubmit_otc_bank(otc_bank_resubmit_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->resubmit_otc_bank: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_resubmit_request** | [**OtcBankResubmitRequest**](OtcBankResubmitRequest.md)|  | 

### Return type

[**OtcBankMutationResponse**](OtcBankMutationResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | On success, code is 0. Expired compliance supplements return 71101804. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_otc_upload_pre_upload**
> OtcUploadPreUploadResponse create_otc_upload_pre_upload(otc_upload_pre_upload_request)

Pre-upload file (temporary bucket)

Get temporary upload credentials. Post fields unchanged to url, add file last (1 byte to 10 MB), then submit the business request after upload.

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
api_instance = gate_api.OTCApi(api_client)
otc_upload_pre_upload_request = gate_api.OtcUploadPreUploadRequest() # OtcUploadPreUploadRequest | 

try:
    # Pre-upload file (temporary bucket)
    api_response = api_instance.create_otc_upload_pre_upload(otc_upload_pre_upload_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->create_otc_upload_pre_upload: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_upload_pre_upload_request** | [**OtcUploadPreUploadRequest**](OtcUploadPreUploadRequest.md)|  | 

### Return type

[**OtcUploadPreUploadResponse**](OtcUploadPreUploadResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Pre-upload credentials issued successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_otc_order_paid**
> OtcActionResponse mark_otc_order_paid(otc_mark_order_paid_request)

Mark fiat order as paid (deposit confirmation)

Mark a fiat buy order as paid (deposit confirmation). **A user payment receipt must be uploaded**: `payment_receipt_file_key` is required; supported formats are jpg / jpeg / png / pdf, with a maximum size of 10 MB per file (validated jointly by the service and gateway). The compatible field name `payment_receipt` depends on the gateway and production contract. The persisted field is `otc_trade_record.payment_receipt_file_key`. The Pay Inner path is `POST .../pay/order_set_paid` (which commonly identifies orders by `client_order_id`); the Inner path corresponding to this OpenAPI operation, `POST /order/paid`, still primarily uses `order_id`. If the gateway standardizes on the merchant order ID, follow the gateway documentation.  **Recommended pre-upload flow**: first call `POST /otc/upload/pre_upload` (`scene=general`) and upload directly to the temporary bucket, then pass the returned **base64 `file_key` unchanged** (do not decode) to this endpoint. The service validates the uid and object existence before moving the object to the production bucket. A cross-user key returns `Invalid parameters file_key`; an object that has not been uploaded returns `Invalid parameters file not uploaded`. The legacy flow using a base64 key for an object uploaded directly to the production bucket remains supported.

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
api_instance = gate_api.OTCApi(api_client)
otc_mark_order_paid_request = gate_api.OtcMarkOrderPaidRequest() # OtcMarkOrderPaidRequest | 

try:
    # Mark fiat order as paid (deposit confirmation)
    api_response = api_instance.mark_otc_order_paid(otc_mark_order_paid_request)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->mark_otc_order_paid: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_mark_order_paid_request** | [**OtcMarkOrderPaidRequest**](OtcMarkOrderPaidRequest.md)|  | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The order has been marked as paid |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_otc_order**
> OtcActionResponse cancel_otc_order(order_id)

Fiat order cancellation

Cancel fiat order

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
api_instance = gate_api.OTCApi(api_client)
order_id = 'order_id_example' # str | Order ID

try:
    # Fiat order cancellation
    api_response = api_instance.cancel_otc_order(order_id)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->cancel_otc_order: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Order ID | 

### Return type

[**OtcActionResponse**](OtcActionResponse.md)

### Authorization

[apiv4](../README.md#apiv4)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Order cancelled successfully |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_otc_orders**
> OtcOrderListResponse list_otc_orders(type=type, fiat_currency=fiat_currency, crypto_currency=crypto_currency, start_time=start_time, end_time=end_time, status=status, pn=pn, ps=ps)

Fiat order list

Query the fiat order list with filters such as type, currency, time range, and status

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
api_instance = gate_api.OTCApi(api_client)
type = 'type_example' # str | BUY for on-ramp, SELL for off-ramp (optional)
fiat_currency = 'fiat_currency_example' # str | Fiat currency (optional)
crypto_currency = 'crypto_currency_example' # str | Digital currency (optional)
start_time = 'start_time_example' # str | starttime   for example : 2025-09-09 (optional)
end_time = 'end_time_example' # str | endtime  for example :2025-09-09 (optional)
status = 'status_example' # str | DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed (optional)
pn = 'pn_example' # str | Page number (optional)
ps = 'ps_example' # str | Number of items per page (optional)

try:
    # Fiat order list
    api_response = api_instance.list_otc_orders(type=type, fiat_currency=fiat_currency, crypto_currency=crypto_currency, start_time=start_time, end_time=end_time, status=status, pn=pn, ps=ps)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->list_otc_orders: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type** | **str**| BUY for on-ramp, SELL for off-ramp | [optional] 
 **fiat_currency** | **str**| Fiat currency | [optional] 
 **crypto_currency** | **str**| Digital currency | [optional] 
 **start_time** | **str**| starttime   for example : 2025-09-09 | [optional] 
 **end_time** | **str**| endtime  for example :2025-09-09 | [optional] 
 **status** | **str**| DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed | [optional] 
 **pn** | **str**| Page number | [optional] 
 **ps** | **str**| Number of items per page | [optional] 

### Return type

[**OtcOrderListResponse**](OtcOrderListResponse.md)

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

# **list_stable_coin_orders**
> OtcStableCoinOrderListResponse list_stable_coin_orders(page_size=page_size, page_number=page_number, coin_name=coin_name, start_time=start_time, end_time=end_time, status=status)

Stablecoin order list

Query stablecoin order list with filtering by currency, time range, status, etc.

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
api_instance = gate_api.OTCApi(api_client)
page_size = '10' # str | Number of records per page (optional)
page_number = '1' # str | Page number (optional)
coin_name = 'USDT' # str | ordercurrency (optional)
start_time = 'start_time_example' # str | Start Time (optional)
end_time = 'end_time_example' # str | End time (optional)
status = 'status_example' # str | Status: PROCESSING: in progress / DONE：completed / FAILED: failed (optional)

try:
    # Stablecoin order list
    api_response = api_instance.list_stable_coin_orders(page_size=page_size, page_number=page_number, coin_name=coin_name, start_time=start_time, end_time=end_time, status=status)
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->list_stable_coin_orders: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **str**| Number of records per page | [optional] 
 **page_number** | **str**| Page number | [optional] 
 **coin_name** | **str**| ordercurrency | [optional] 
 **start_time** | **str**| Start Time | [optional] 
 **end_time** | **str**| End time | [optional] 
 **status** | **str**| Status: PROCESSING: in progress / DONE：completed / FAILED: failed | [optional] 

### Return type

[**OtcStableCoinOrderListResponse**](OtcStableCoinOrderListResponse.md)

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

# **get_stable_coin_order_detail**
> OtcStableCoinOrderDetailResponse get_stable_coin_order_detail(order_id=order_id, merchant_order_id=merchant_order_id)

Stablecoin order details

Retrieve one online stablecoin order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. For example, if the creation response was lost, use `GET /otc/stable_coin/order/detail?merchant_order_id=SC-82`. The Flash Swap ID, `client_order_id`, cannot be used for this query. The strings `pay_amount`, `get_amount`, `actual_get_amount` and `rate` are scaled by 10^8. Divide each by 10^8 for the actual value. The order list returns display values. Before funds are issued, `actual_get_amount` may be null. No conversion is needed in that case. A response with `code=0` indicates a successful query. The order status is `PROCESSING` (in progress), `DONE` (completed) or `FAILED` (failed). The `transfer_status` field retains the raw transfer status.

### Example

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
api_instance = gate_api.OTCApi(api_client)

try:
    # Stablecoin order details
    api_response = api_instance.get_stable_coin_order_detail(merchant_order_id="SC-82")
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->get_stable_coin_order_detail: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **int**| Platform order ID from data.order_id in the creation response or data.lists[].id in the order list. Specify this or merchant_order_id. | [optional] 
 **merchant_order_id** | **str**| Merchant order ID supplied at creation. Specify this or order_id. | [optional] 

### Return type

[**OtcStableCoinOrderDetailResponse**](OtcStableCoinOrderDetailResponse.md)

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

# **get_otc_order_detail**
> OtcOrderDetailResponse get_otc_order_detail(order_id=order_id, merchant_order_id=merchant_order_id, order_type=order_type)

Fiat order details

Retrieve a fiat order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. Only online orders support lookup by merchant order ID, for example `GET /otc/order/detail?merchant_order_id=FIAT-265`. Omit `order_type` or set it to `1` for this lookup.

### Example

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
api_instance = gate_api.OTCApi(api_client)

try:
    # Fiat order details
    api_response = api_instance.get_otc_order_detail(merchant_order_id="FIAT-265")
    print(api_response)
except GateApiException as ex:
    print("Gate api exception, label: %s, message: %s\n" % (ex.label, ex.message))
except ApiException as e:
    print("Exception when calling OTCApi->get_otc_order_detail: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**| Platform order ID. Specify this or merchant_order_id. | [optional] 
 **merchant_order_id** | **str**| Merchant order ID supplied at creation. Specify this or order_id. | [optional] 
 **order_type** | **int**| Order type. 1 for online, 2 for offline. When querying by merchant order ID, omit this parameter or use 1. | [optional] [default to 1]

### Return type

[**OtcOrderDetailResponse**](OtcOrderDetailResponse.md)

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

