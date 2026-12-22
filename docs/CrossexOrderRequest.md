# CrossexOrderRequest

Place Order Request Body
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** | Client-defined Order ID, supports letters (a-z), numbers (0-9), symbols (-, _) only | [optional] 
**symbol** | **str** | Unique symbol in &#x60;Exchange_Business_Base_Counter&#x60; format. Examples: - Binance ADA/USDT spot: &#x60;BINANCE_SPOT_ADA_USDT&#x60; - OKX ADA/USDT USDT-margined perpetual: &#x60;OKX_FUTURE_ADA_USDT&#x60; - Gate ADA/USDT spot margin: &#x60;GATE_MARGIN_ADA_USDT&#x60; - Bybit ADA/USDT spot: &#x60;BYBIT_SPOT_ADA_USDT&#x60; - Kraken ADA/USD futures: &#x60;KRAKEN_FUTURE_ADA_USD&#x60; - Hyperliquid ADA/USDC futures: &#x60;HYPERLIQUID_FUTURE_ADA_USDC&#x60; - Deribit ADA/USDC futures: &#x60;DERIBIT_FUTURE_ADA_USDC&#x60; - Lighter ADA/USDC futures: &#x60;LIGHTER_FUTURE_ADA_USDC&#x60; - US stock AAPL: &#x60;US_STOCK_AAPL_USDT&#x60; - Hong Kong stock 00700: &#x60;HK_STOCK_00700_USDT&#x60; - US ETF SPY: &#x60;US_ETF_SPY_USDT&#x60; CrossEx supports spot, USDT-margined perpetual futures, spot margin, stock, and ETF orders. Bybit and Deribit do not currently support spot margin. Kraken, Hyperliquid, Lighter, and Aster do not currently support spot or spot margin. Stocks and ETFs are available only in cross-exchange account mode. | 
**side** | **str** | BUY, SELL | 
**type** | **str** | Order type (default: &#x60;LIMIT&#x60;; supported types: &#x60;LIMIT&#x60;, &#x60;MARKET&#x60;) | [optional] [default to 'LIMIT']
**time_in_force** | **str** | Time-in-force policy. Defaults to &#x60;GTC&#x60;.  - &#x60;GTC&#x60;: Good Till Cancelled - &#x60;IOC&#x60;: Immediate Or Cancel - &#x60;FOK&#x60;: Fill Or Kill - &#x60;POC&#x60;: Post Only (Pending or Cancelled) - &#x60;RPI&#x60;: Retail Price Improvement  Stock and ETF orders support only &#x60;GTC&#x60;. Hyperliquid, Lighter, and Aster futures do not support &#x60;FOK&#x60;. | [optional] [default to 'GTC']
**qty** | **str** | Order quantity (required except for spot and margin market buys; qty is required for stocks and ETFs) | [optional] 
**price** | **str** | Limit order price (required for limit orders). Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [optional] 
**quote_qty** | **str** | Order quote quantity, required for spot and margin market buys. Stock and ETF orders do not support quote_qty | [optional] 
**reduce_only** | **str** | Reduce-only: &#x60;true&#x60; or &#x60;false&#x60; | [optional] 
**position_side** | **str** | Position side: &#x60;NONE&#x60;, &#x60;LONG&#x60;, &#x60;SHORT&#x60; Defaults to &#x60;NONE&#x60; (single position mode) if not specified | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


