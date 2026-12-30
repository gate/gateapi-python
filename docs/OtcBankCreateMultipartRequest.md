# OtcBankCreateMultipartRequest

Form request for adding a bank account. In the compliance flow, send bank_materials as a serialized JSON object in a single form field. When submitting proof of account opening in the legacy flow, upload documentation_file directly or submit both documentation_file_key and file_type from the pre-upload flow. API bank creation is exempt from address-proof and liveness checks.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_account_name** | **str** | Bank account holder name in plain UTF-8. | 
**bank_name** | **str** |  | 
**bank_country** | **str** |  | 
**bank_address** | **str** |  | 
**iban** | **str** |  | 
**swift** | **str** |  | 
**remittance_line_number** | **str** |  | [optional] 
**agent_bank_name** | **str** |  | [optional] 
**agent_bank_swift** | **str** |  | [optional] 
**documentation_file** | **str** | Multipart direct upload; mutually exclusive with documentation_file_key | [optional] 
**documentation_file_key** | **str** | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional] 
**file_type** | **str** | Required when using documentation_file_key; plaintext MIME or its base64 | [optional] 
**request_id** | **str** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**bank_materials** | **str** | JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional] 
**binding_reason** | **str** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **str** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **str** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


