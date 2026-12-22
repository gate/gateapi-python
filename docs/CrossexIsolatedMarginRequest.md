# CrossexIsolatedMarginRequest

Request body for increasing or decreasing isolated margin
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **str** | Hyperliquid futures trading pair | 
**margin** | **str** | Isolated margin adjustment amount. A positive value adds margin, and a negative value removes it. Values with more than two decimal places are truncated toward zero. When adding margin, the USDT equivalent of the added amount must be at most 80% of the account&#39;s available margin. | 
**position_side** | **str** | Position side. In one-way mode (&#x60;SINGLE&#x60;), omitting this field uses &#x60;NONE&#x60;. In hedge mode (&#x60;DUAL&#x60;), specify &#x60;LONG&#x60; or &#x60;SHORT&#x60;. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


