# OtcBankMaterialViews

Categorized files. Submissions allow at most 5 files per category, each 1-10485760 bytes, in JPEG, PNG or PDF format. Omitted categories retain authorized files, [] clears a category and a nonempty array replaces it. Clearing a required category without a valid substitute is rejected. Displayed files do not authorize reuse on another bank.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**proof_account_opening** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Proof of account opening or a bank card photo containing the holder name and account number. | [optional] 
**bank_statement** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Bank statements for the past three months, separate from proof of account opening. | [optional] 
**address_proof** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Legacy address-proof category. API bank creation is exempt from address-proof verification and does not require this category. | [optional] 
**certificate** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Business activity or company registration certificate, not proof of bank account opening. | [optional] 
**hk_incorporation_certificate** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Hong Kong Certificate of Incorporation (CI), when required by the applicable rules. | [optional] 
**share_holders** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Evidence identifying company directors and shareholders. | [optional] 
**hk_annual_return** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Hong Kong annual return (NAR1) or incorporation form (NNC1), as applicable to the company. | [optional] 
**passport** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Identity documents for directors and shareholders; passports are recommended. | [optional] 
**share_holding_structure** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Ownership structure chart with a director signature, company seal and applicable ultimate beneficial owner details. | [optional] 
**additional** | [**list[OtcBankMaterialViewFile]**](OtcBankMaterialViewFile.md) | Additional documents. Historical funds_statement files are displayed here and are not bank statements. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


