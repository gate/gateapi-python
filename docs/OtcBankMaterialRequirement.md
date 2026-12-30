# OtcBankMaterialRequirement

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Material category: proof_account_opening&#x3D;Proof of account opening or a bank card photo containing the holder name and account number.; bank_statement&#x3D;Bank statements for the past three months, separate from proof of account opening.; address_proof&#x3D;Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category.; certificate&#x3D;Business activity or company registration certificate, not proof of bank account opening.; hk_incorporation_certificate&#x3D;Hong Kong Certificate of Incorporation (CI), when required by the applicable rules.; share_holders&#x3D;Evidence identifying company directors and shareholders.; hk_annual_return&#x3D;Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company.; passport&#x3D;Identity documents for directors and shareholders; passports are recommended.; share_holding_structure&#x3D;Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details.; additional&#x3D;Additional documents. Historical funds_statement files are displayed here and are not bank statements. | 
**required** | **bool** | true&#x3D;required; false&#x3D;optional; an omitted field means applicability is unresolved and must not be treated as false. | [optional] 
**scope** | **str** | bank&#x3D;current bank; company&#x3D;company; account&#x3D;account identity. | [optional] 
**min_files** | **int** | Minimum number of files; null when applicability is unresolved. | [optional] 
**max_files** | **int** | At most 5 files per category. | [optional] 
**min_file_bytes** | **int** | At least 1 byte per file. | [optional] 
**max_file_bytes** | **int** | At most 10485760 bytes (10MB) per file. | [optional] 
**allowed_file_types** | **list[str]** | File MIME types allowed for the current material category. When submitting files in this category, use one of these values as the plain-text file_type. | [optional] 
**reuse_status** | **str** | available&#x3D;reusable; unavailable&#x3D;not reusable; pending&#x3D;reuse evidence is pending. | [optional] 
**reusable_files** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) |  | [optional] 
**reuse_reason** | **str** | Reason for reuse availability or unavailability. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


