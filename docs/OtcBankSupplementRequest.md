# OtcBankSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**original_bank_id** | **str** | Current original bank ID, not the rejected application ID. | 
**request_id** | **str** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**bank_materials** | [**OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] 
**binding_reason** | **str** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **str** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **str** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


