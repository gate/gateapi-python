# CreateFuturesOrderAllOf

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rpi_taker_access** | **bool** | Whether to request RPI taker eligibility for this order through Speed Bump. Only orders with &#x60;tif&#x3D;ioc&#x60; or &#x60;tif&#x3D;fok&#x60; are supported; market orders (&#x60;price&#x3D;0&#x60;) must use &#x60;ioc&#x60;. A limit order defaults to &#x60;gtc&#x60; when &#x60;tif&#x60; is omitted and cannot use true. true: accept the platform wait to obtain RPI taker eligibility for this order; false or omitted: preserve existing order behavior. The platform sets the wait, initially 20 ms. This is not total request latency and does not guarantee a fill. Single orders only. See [RPI liquidity access (Speed Bump)](/apiv4/en/#rpi-taker-access). | [optional] [default to False]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


