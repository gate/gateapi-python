# OtcBankAddPermission

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**can_add_bank** | **bool** | Whether adding a bank is allowed; this does not approve materials or other admission checks. | [optional] 
**block_reason** | **str** | BANK_LIMIT_TOTAL_REACHED&#x3D;cumulative limit; BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent limit; null&#x3D;no quota block. | [optional] 
**message_key** | **str** | account_bank_limit&#x3D;cumulative-limit translation key; account_bank_concurrent&#x3D;concurrent-limit translation key; null when not blocked. | [optional] 
**message_params** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


