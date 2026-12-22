# CrossexTrade

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** | User ID | [optional] 
**transaction_id** | **str** | filledrecordsID | [optional] 
**order_id** | **str** | Order ID | [optional] 
**text** | **str** | User Order ID | [optional] 
**symbol** | **str** | Currency pair | [optional] 
**exchange_type** | **str** | Trading venue. For a stock or ETF fill, returns the listing market (&#x60;US&#x60;, &#x60;HK&#x60;, &#x60;KR&#x60;, or &#x60;JP&#x60;). | [optional] 
**business_type** | **str** | Business type. The value is &#x60;STOCK&#x60; for a stock or &#x60;ETF&#x60; for an ETF. | [optional] 
**side** | **str** | Buy/Sell Direction | [optional] 
**qty** | **str** | Trading size | [optional] 
**price** | **str** | Fill price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [optional] 
**fx_rate** | **str** | Settlement exchange rate used for this stock or ETF fill, as a decimal string. The value is the amount of USDT per unit of the listing market&#39;s quote currency. This field may be absent from older fills. | [optional] 
**fee** | **str** | Fee | [optional] 
**fee_coin** | **str** | Fee currency | [optional] 
**fee_rate** | **str** | Fee Rate | [optional] 
**match_role** | **str** | Filled Role | [optional] 
**rpnl** | **str** | Realized P&amp;L | [optional] 
**position_mode** | **str** | Position Mode | [optional] 
**position_side** | **str** | Position Direction | [optional] 
**create_time** | **str** | Created time | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


