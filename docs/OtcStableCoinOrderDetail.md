# OtcStableCoinOrderDetail

Online stablecoin order details with amounts and exchange rate scaled by 10^8
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Order ID | 
**uid** | **int** | User ID | [optional] 
**trade_no** | **str** | Transaction reference number | 
**source** | **str** | Order Origin | [optional] 
**pay_coin** | **str** | Payment currency | 
**get_coin** | **str** | Received currency | 
**pay_amount** | **str** | Payment amount as a string scaled by 10^8 | 
**get_amount** | **str** | Receive amount as a string scaled by 10^8 | 
**actual_get_amount** | **str** | Actual amount delivered as a string scaled by 10^8. May be null before delivery. | [optional] 
**rate** | **str** | Exchange rate as a string scaled by 10^8. The rate is pay_amount / get_amount. | 
**status** | **str** | Order display status: PROCESSING (in progress), DONE (completed), or FAILED (failed) | 
**transfer_status** | **str** | Raw transfer status, such as DONE or TRANSFER_REFUND | [optional] 
**client_order_id** | **str** | Conversion order ID | [optional] 
**paid_time** | **str** | User payment time in YYYY-MM-DD HH:mm:ss format. May be null before payment. | [optional] 
**create_time** | **str** | Creation time in YYYY-MM-DD HH:mm:ss format | 
**update_time** | **str** | Last update time in YYYY-MM-DD HH:mm:ss format. May be null. | [optional] 
**order_type** | **str** | Order type. Always the string 1 for online orders. | 
**order_type_text** | **str** | Order type label. Always Online for online orders. | 
**merchant_order_id** | **str** | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


