# CrossexAccountAsset

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **str** | User ID | [optional] 
**coin** | **str** | Currency | [optional] 
**exchange_type** | **str** | Exchange | [optional] 
**price** | **str** | Asset valuation price in USDT. Returns &#x60;\&quot;1\&quot;&#x60; for USDT. For other assets, returns the index price if available, or the latest price for the corresponding spot pair if no index price is available. | [optional] 
**balance** | **str** | Balance | [optional] 
**upnl** | **str** | Unrealized P&amp;L | [optional] 
**equity** | **str** | Net margin equity for the currency | [optional] 
**futures_initial_margin** | **str** | Currency-specific futures initial margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] 
**futures_maintenance_margin** | **str** | Currency-specific futures maintenance margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] 
**borrowing_initial_margin** | **str** | Currency-specific margin trading initial margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | 
**borrowing_maintenance_margin** | **str** | Currency-specific margin trading maintenance margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | 
**available_balance** | **str** | Available Balance | [optional] 
**liability** | **str** | Liability for the currency. This value is populated only for USDT, USDC, or USD | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


