# CrossexPredictionOrder

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **int** | User ID | [optional] 
**order_id** | **int** | Order ID | [optional] 
**text** | **str** | User-defined Order ID | [optional] 
**symbol** | **str** | Market symbol | [optional] 
**outcome** | **str** | Outcome (YES or NO) | [optional] 
**side** | **str** | Order side (BUY or SELL) | [optional] 
**type** | **str** | Order type (LIMIT or MARKET) | [optional] 
**attribute** | **str** | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order) | [optional] 
**qty** | **str** | Number of shares ordered | [optional] 
**quote_qty** | **str** | Market buy amount | [optional] 
**price** | **str** | Order price | [optional] 
**executed_qty** | **str** | Total shares filled | [optional] 
**executed_avg_price** | **str** | Average fill price | [optional] 
**executed_amount** | **str** | Total value of fills | [optional] 
**time_in_force** | **str** | Time in force | [optional] 
**state** | **str** | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL) | [optional] 
**reason** | **str** | Reason for the order status | [optional] 
**last_executed_qty** | **str** | Shares in the most recent fill | [optional] 
**last_executed_price** | **str** | Price of the most recent fill | [optional] 
**last_executed_amount** | **str** | Value of the most recent fill | [optional] 
**fee** | **str** | Fee | [optional] 
**fee_coin** | **str** | Fee currency | [optional] 
**create_time** | **int** | Creation time in milliseconds | [optional] 
**update_time** | **int** | Last update time in milliseconds | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


