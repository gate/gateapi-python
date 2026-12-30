# OtcBankEnterpriseSupplementMultipartRequest

Ordinary supplementation retains the legacy file fields or relationship_proof below. Compliance supplementation selects evidence from the dynamic checklist and does not require legacy categories. bank_materials is a JSON object string; omit it or use {} to retain evidence. Direct uploads use category or category[] field names, with at most 5 files per category.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uid** | **str** |  | [optional] 
**bank_id** | **str** |  | 
**certificate** | **str** | Business license / registration certificate file content (multipart file field, binary/Base64) | [optional] 
**share_holders** | **str** | Register of shareholders file content (multipart file field, binary/Base64) | [optional] 
**passport** | **str** | Legal representative / shareholder passport file content (multipart file field, binary/Base64) | [optional] 
**share_holding_structure** | **str** | Ownership structure chart file content (multipart file field, binary/Base64) | [optional] 
**funds_statement** | **str** | Proof-of-funds file content (multipart file field, binary/Base64, optional) | [optional] 
**additional** | **str** | Other supplementary material file content (multipart file field, binary/Base64, optional) | [optional] 
**relationship_proof** | **str** | Optional. JSON string of relationship_proof. | [optional] 
**supplement_type** | **str** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 
**request_id** | **str** | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**binding_reason** | **str** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **str** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **str** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
**bank_materials** | **str** | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


