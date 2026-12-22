# MyFuturesTrade

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Fill ID | [optional] 
**create_time** | **float** | Fill Time | [optional] 
**create_time_us** | **int** | Trade creation time, Unix timestamp in microseconds. Returned only when the header is set to &#x60;microsecond&#x60;, the account uses Futures 3.0, and the query path supports microsecond timestamps | [optional] 
**contract** | **str** | Futures contract | [optional] 
**order_id** | **str** | Related order ID | [optional] 
**size** | **str** | Trading size | [optional] 
**close_size** | **str** | Number of closed positions:  close_size&#x3D;0 &amp;&amp; size＞0 Open long position close_size&#x3D;0 &amp;&amp; size＜0 Open short position close_size&gt;0 &amp;&amp; size&gt;0 &amp;&amp; size &lt;&#x3D; close_size Close short position close_size&gt;0 &amp;&amp; size&gt;0 &amp;&amp; size &gt; close_size Close short position and open long position close_size&lt;0 &amp;&amp; size&lt;0 &amp;&amp; size &gt;&#x3D; close_size Close long position close_size&lt;0 &amp;&amp; size&lt;0 &amp;&amp; size &lt; close_size Close long position and open short position | [optional] 
**price** | **str** | Fill Price | [optional] 
**role** | **str** | Trade role. taker - taker, maker - maker | [optional] 
**text** | **str** | Order custom information | [optional] 
**fee** | **str** | Trade fee | [optional] 
**point_fee** | **str** | Points used to deduct trade fee | [optional] 
**trade_value** | **str** | trade value | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


