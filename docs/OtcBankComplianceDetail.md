# OtcBankComplianceDetail

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_id** | **str** | Bank ID as a decimal string. | 
**current_bank_id** | **str** | Current effective bank ID after a successful replacement. | [optional] 
**bank_account_name** | **str** | Bank account holder name in plain UTF-8. | [optional] 
**bank_name** | **str** | Bank name | [optional] 
**bank_country** | **str** | Bank country or region identifier. | [optional] 
**bank_country_name** | **str** | Bank country or region name. | [optional] 
**bank_address** | **str** | Bank address | [optional] 
**iban** | **str** | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed. | [optional] 
**iban_masked** | **str** | Masked account number, displayed consistently with iban. | [optional] 
**swift** | **str** | Bank SWIFT/BIC. | [optional] 
**remittance_line_number** | **str** | Routing number; may be empty. | [optional] 
**agent_bank_name** | **str** | Intermediary bank name; may be empty. | [optional] 
**agent_bank_swift** | **str** | Intermediary bank SWIFT; may be empty. | [optional] 
**status** | **int** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | 
**is_default** | **int** | 0&#x3D;not default; 1&#x3D;default. | [optional] 
**is_same_name_account** | **int** | 0&#x3D;non-same-name; 1&#x3D;same-name, determined by the server. | [optional] 
**is_corporate** | **int** | 0&#x3D;individual bank; 1&#x3D;corporate bank. | [optional] 
**compliance_status** | **str** | Compliance review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] 
**channel_status** | **str** | Channel review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] 
**channel_pending_reason** | **str** | to_authenticate&#x3D;awaiting authentication; reviewing&#x3D;channel review in progress; null&#x3D;no applicable detail. | [optional] 
**supplement_status** | **str** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] 
**review_version** | **int** | Latest version of the rejected application for resubmission; do not increment it locally. | [optional] 
**submission_version** | **int** | Server-side submission round. | [optional] 
**allowed_actions** | **list[str]** | Server-authorized actions: delete&#x3D;delete; view&#x3D;details; supplement&#x3D;supplement; resubmit&#x3D;resubmit rejection; set_default&#x3D;set default; bind_new&#x3D;add a new bank. | [optional] 
**binding_reason** | **str** | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable. | [optional] 
**withdrawal_relationship** | **str** | Withdrawal relationship explanation, at most 500 characters; empty if unavailable. | [optional] 
**bank_materials** | [**OtcBankMaterialViews**](OtcBankMaterialViews.md) |  | [optional] 
**quota** | [**OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**original_bank_id** | **str** | Bank ID as a decimal string. | [optional] 
**active_supplement_bank_id** | **str** | Bank ID as a decimal string. | [optional] 
**replaced_by_bank_id** | **str** | Bank ID as a decimal string. | [optional] 
**compliance_memo** | **str** | Compliance review notes. | [optional] 
**channel_memo** | **str** | Channel review notes. | [optional] 
**reject_reason** | **str** | Current rejection reason. | [optional] 
**supplement_reject_reason** | **str** | Supplement rejection reason. | [optional] 
**approved_at** | **datetime** | Approval time for the current application. UTC. | [optional] 
**first_approved_at** | **datetime** | First approval time. UTC. | [optional] 
**cooling_off_expire_at** | **datetime** | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC. | [optional] 
**deadline_at** | **datetime** | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] 
**cooling_off_remaining_seconds** | **int** | Remaining cooling-off seconds. | [optional] 
**can_order** | **bool** | Whether bank lifecycle conditions allow orders; other trading admission checks still apply. | [optional] 
**can_delete** | **bool** | Whether deletion is currently allowed. | [optional] 
**activation_pending** | **bool** | Whether both reviews passed but quota activation is pending. | [optional] 
**supplement_overdue** | **bool** | Whether supplementation is overdue. | [optional] 
**activation_block_reason** | **str** | BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent capacity is exhausted; null when not blocked. | [optional] 
**trade_block_reason** | **str** | BANK_COOLING_OFF&#x3D;cooling-off period; BANK_SUPPLEMENT_EXPIRED&#x3D;overdue supplementation; null when not blocked. | [optional] 
**supplement_source** | **str** | none&#x3D;none; legacy_rollout&#x3D;historical migration; missing_statement&#x3D;missing bank statement. | [optional] 
**lifecycle_reject_reason** | **str** | supplement_expired&#x3D;rejected for overdue supplementation; otherwise null. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


