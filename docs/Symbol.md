# Symbol

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **str** | Unique trading pair identifier in the format ExchangeType_BusinessType_Base_Counter. Stocks and ETFs use the market as ExchangeType (US/HK/KR/JP) and STOCK or ETF as the business type, for example US_STOCK_AAPL_USDT, HK_STOCK_00700_USDT, or US_ETF_SPY_USDT. | 
**exchange_type** | **str** | Trading venue (&#x60;BINANCE&#x60;, &#x60;OKX&#x60;, &#x60;GATE&#x60;, &#x60;BYBIT&#x60;, &#x60;KRAKEN&#x60;, &#x60;HYPERLIQUID&#x60;, &#x60;DERIBIT&#x60;, &#x60;LIGHTER&#x60;, or &#x60;ASTER&#x60;). For stocks and ETFs, returns the listing market (&#x60;US&#x60;, &#x60;HK&#x60;, &#x60;KR&#x60;, or &#x60;JP&#x60;). | 
**business_type** | **str** | Business type (SPOT: spot / FUTURE: futures / MARGIN: margin / STOCK: stocks / ETF: exchange-traded funds) | 
**state** | **str** | Trading status (&#x60;live&#x60;: active, &#x60;suspend&#x60;: suspended, &#x60;rebase&#x60;: contract position adjustment has started) | 
**min_size** | **str** | Minimum order quantity | 
**min_notional** | **str** | Minimum Order Value | 
**lot_size** | **str** | Quantity Step | 
**tick_size** | **str** | Price Step | 
**max_num_orders** | **str** | Maximum number of open orders | 
**max_market_size** | **str** | Maximum Market Order Quantity | 
**max_limit_size** | **str** | Maximum order quantity for limit orders. | 
**contract_size** | **str** | Contract multiplier (deprecated; quantity is used uniformly) | 
**liquidation_fee** | **str** | Liquidation Fee Rate | 
**delist_time** | **str** | Millisecond timestamp; &#x60;0&#x60; means not delisted. | 
**support_rpi** | **str** | Whether RPI order placement is supported (true if supported; false otherwise) | [optional] 
**support_cross** | **str** | Whether cross-margin order placement is supported (true if supported; false otherwise) | [optional] 
**tag** | **str** | Tag information. Hyperliquid returns DEX information, stocks and ETFs return the security description, and other businesses return an empty string | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


