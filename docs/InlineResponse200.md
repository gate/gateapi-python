# InlineResponse200

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exchange_type** | **str** | Exchange | [optional] 
**spot_maker_fee** | **str** | spotMakerfee rate | 
**spot_taker_fee** | **str** | spotTakerfee rate | 
**spot_rpi_maker_fee** | **str** | Spot RPI order maker fee rate | [optional] 
**future_maker_fee** | **str** | contractMakerfee rate | 
**future_taker_fee** | **str** | contractTakerfee rate | 
**future_rpi_maker_fee** | **str** | Futures RPI order maker fee rate | [optional] 
**special_fee_list** | [**list[CrossexSpecialFee]**](CrossexSpecialFee.md) | Special fee rates by trading pair. - Binance TradFi futures use a zero maker fee rate and half the user&#39;s futures taker fee rate. - Bybit TradFi futures use a zero maker fee rate. The taker fee rate is the user&#39;s futures taker fee rate multiplied by the configured factor. - Gate TradFi futures use the applicable VIP tier and fee configuration. Market-maker fee settings affect when the maker fee rate applies. - An entry may include &#x60;rpi_fee_rate&#x60; when the user is eligible for RPI and the trading pair supports it. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


