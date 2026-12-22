# Currency

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** | Currency symbol | [optional] 
**name** | **str** | Currency name | [optional] 
**delisted** | **bool** | Whether currency is de-listed | [optional] 
**withdraw_disabled** | **bool** | Whether currency&#39;s withdrawal is disabled (deprecated) | [optional] 
**withdraw_delayed** | **bool** | Whether currency&#39;s withdrawal is delayed (deprecated) | [optional] 
**deposit_disabled** | **bool** | Whether currency&#39;s deposit is disabled (deprecated) | [optional] 
**trade_disabled** | **bool** | Whether currency&#39;s trading is disabled | [optional] 
**fixed_rate** | **str** | Fixed fee rate. Only for fixed rate currencies, not valid for normal currencies | [optional] 
**chain** | **str** | The main chain corresponding to the coin | [optional] 
**chains** | [**list[SpotCurrencyChain]**](SpotCurrencyChain.md) | All blockchains associated with this currency. | [optional] 
**total_supply** | **str** | Total supply | [optional] 
**market_cap** | **str** | Market cap | [optional] 
**tokenized_security_info** | [**TokenizedSecurityInfo**](TokenizedSecurityInfo.md) |  | [optional] 
**category** | **list[str]** | Currency categories - stocks: Stocks - metals: Metals - indices: Indices - forex: Forex - commodities: Commodities | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


