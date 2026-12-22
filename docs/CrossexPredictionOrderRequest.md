# CrossexPredictionOrderRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **str** | Market symbol returned by the prediction market trading rules endpoint. | 
**outcome** | **str** | Outcome. YES and NO correspond to yes_outcome and no_outcome in the trading rules, respectively. | 
**side** | **str** | Order side. BUY to buy or SELL to sell. | 
**type** | **str** | Order type. LIMIT for a limit order or MARKET for a market order. | [optional] [default to 'LIMIT']
**time_in_force** | **str** | Limit orders support GTC (good till canceled) and POC (post only). Market orders support IOC (immediate or cancel) and FOK (fill or kill). | 
**qty** | **str** | Number of shares. Required for limit orders and market sells. Must be greater than 0, at most 1,000,000, and comply with min_size and lot_size. Ignored for market buys. | [optional] 
**quote_qty** | **str** | USDC amount required for market buys. Must not exceed 1,000,000 and must remain positive after truncation to one decimal place. | [optional] 
**price** | **str** | Limit price per share. Required for limit orders. Must be greater than 0, less than 1, and a multiple of tick_size. Ignored for market orders. | [optional] 
**text** | **str** | Client order ID. Use only ASCII letters, digits, underscores, and hyphens. Leave blank to use the system order ID. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


