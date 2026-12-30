# OtcBankQuota

Defaults are cumulative/concurrent limits of 10/5 for individuals and 40/20 for enterprises. Effective configuration takes precedence. Valid supplementation reuses the original logical group without an extra cumulative slot.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner_uid** | **str** | Original user UID owning the quota; it is not a client-selectable request parameter. | [optional] 
**total_limit** | **int** | Cumulative bank limit. | [optional] 
**total_occupied_count** | **int** | Cumulative occupied count, including occupied pending review groups. | [optional] 
**active_limit** | **int** | Concurrent approved-bank limit. | [optional] 
**active_count** | **int** | Current number of approved logical bank groups. | [optional] 
**total_remaining** | **int** | Remaining cumulative capacity. | [optional] 
**active_remaining** | **int** | Remaining concurrent capacity. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


