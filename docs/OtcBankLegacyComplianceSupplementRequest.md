# OtcBankLegacyComplianceSupplementRequest

Materials-only supplementation. Bank details are read-only; omit the holder name, IBAN and other bank fields.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**request_id** | **str** | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**bank_materials** | [**OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] 
**binding_reason** | **str** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **str** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **str** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
**bank_id** | **int** | Current original bank ID, not the rejected child application ID. Multipart forms use its decimal string representation. | 
**supplement_type** | **str** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


