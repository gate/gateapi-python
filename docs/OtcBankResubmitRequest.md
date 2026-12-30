# OtcBankResubmitRequest

Omit unchanged bank fields so the server retains them. Never send a masked IBAN; provide the full value when changing it. Resubmission creates a new review round without reopening a terminal record.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_id** | **str** | Rejected record ID; use the rejected child application ID for a rejected supplement. | 
**review_version** | **int** | Latest version of the rejected application for resubmission; do not increment it locally. | 
**bank_account_name** | **str** | Bank account holder name in plain UTF-8. | [optional] 
**bank_name** | **str** | Bank name | [optional] 
**bank_country** | **str** | Bank country or region identifier. | [optional] 
**bank_address** | **str** | Bank address | [optional] 
**iban** | **str** | Full account number or IBAN, at least 8 characters; masked values are rejected. | [optional] 
**swift** | **str** | Bank SWIFT/BIC. | [optional] 
**remittance_line_number** | **str** | Routing number; may be empty. | [optional] 
**agent_bank_name** | **str** | Intermediary bank name; may be empty. | [optional] 
**agent_bank_swift** | **str** | Intermediary bank SWIFT; may be empty. | [optional] 
**request_id** | **str** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**bank_materials** | [**OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] 
**binding_reason** | **str** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **str** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **str** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


