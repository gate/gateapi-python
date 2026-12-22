# FutureCancelOrderResult

Order cancellation result
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Order ID | [optional] 
**user_id** | **int** | User ID | [optional] 
**succeeded** | **bool** | Whether cancellation succeeded | [optional] 
**message** | **str** | Error description when cancellation fails, empty if successful | [optional] 
**contract** | **str** | Futures contract identifier. Returned on successful cancellation. If cancellation fails, the field is empty or omitted. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


