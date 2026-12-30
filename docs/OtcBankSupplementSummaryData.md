# OtcBankSupplementSummaryData

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_pending** | **bool** | Whether supplementation currently requires user action. | [optional] 
**count** | **int** | Number requiring user action. | [optional] 
**pending_count** | **int** | Compatibility pending count from the same source as count. | [optional] 
**deadline_at** | **datetime** | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] 
**update_url** | **str** | Bank management or supplementation entry; may be empty if not configured. | [optional] 
**error_key** | **str** | Business error identifier. | [optional] 
**message_key** | **str** | Translation key. | [optional] 
**message_params** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**limit** | **int** | Effective limit. | [optional] 
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**add_bank_permission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**errors** | **dict(str, str)** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**pending_dependencies** | **list[str]** | Dependencies that are not ready. | [optional] 
**current_bank_id** | **str** | Bank ID as a decimal string. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


