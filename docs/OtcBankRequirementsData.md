# OtcBankRequirementsData

bank may be returned with bank_id. Legacy funds_statement files appear under additional. Explicit category values, including empty arrays, take precedence.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_type** | **str** | personal&#x3D;individual; enterprise&#x3D;enterprise. | [optional] 
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**items** | [**list[OtcBankMaterialRequirement]**](OtcBankMaterialRequirement.md) |  | [optional] 
**is_same_name_account** | **int** | 0&#x3D;non-same-name; 1&#x3D;same-name; null&#x3D;no holder-name context. | [optional] 
**material_rule_version** | **str** | Current material-rule version. A fallback version does not establish submission readiness. | [optional] 
**skip_material_page** | **bool** | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false. | [optional] 
**material_reuse** | [**OtcBankMaterialReuse**](OtcBankMaterialReuse.md) |  | [optional] 
**agreement** | [**OtcBankAgreement**](OtcBankAgreement.md) |  | [optional] 
**readiness** | [**OtcBankReadiness**](OtcBankReadiness.md) |  | [optional] 
**pending_dependencies** | **list[str]** | BANK_ACCOUNT_NAME_CONTEXT_REQUIRED &#x3D; account name required, NON_SAME_NAME_PERSONAL_NOT_SUPPORTED &#x3D; personal accounts must match the verified name, BANK_AGREEMENT_CONTENT_PENDING &#x3D; non-placeholder agreement unavailable. | [optional] 
**kyc_pending_items** | **list[str]** | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness. | [optional] 
**bank** | [**OtcBankComplianceDetail**](OtcBankComplianceDetail.md) |  | [optional] 
**error_key** | **str** | Business error identifier. | [optional] 
**message_key** | **str** | Translation key. | [optional] 
**message_params** | [**OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**limit** | **int** | Effective limit. | [optional] 
**add_bank_permission** | [**OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**errors** | **dict(str, str)** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**current_bank_id** | **str** | Bank ID as a decimal string. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


