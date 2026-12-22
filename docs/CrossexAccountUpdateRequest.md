# CrossexAccountUpdateRequest

Change Account Request Body
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position_mode** | **str** | Futures position mode (SINGLE/DUAL) | [optional] 
**account_mode** | **str** | Account mode (CROSS_EXCHANGE/ISOLATED_EXCHANGE, default: CROSS_EXCHANGE) | [optional] 
**exchange_type** | **str** | Exchange whose futures position mode to change (&#x60;BINANCE&#x60;, &#x60;OKX&#x60;, &#x60;GATE&#x60;, &#x60;BYBIT&#x60;, &#x60;KRAKEN&#x60;, &#x60;HYPERLIQUID&#x60;, &#x60;DERIBIT&#x60;, &#x60;LIGHTER&#x60;, &#x60;ASTER&#x60;, or &#x60;CROSSEX&#x60;). This field is required for a position-mode change when the current account mode is &#x60;ISOLATED_EXCHANGE&#x60;. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


