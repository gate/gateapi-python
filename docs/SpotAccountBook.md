# SpotAccountBook

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Balance change record ID | [optional] 
**time** | **int** | The timestamp of the change (in milliseconds) | [optional] 
**currency** | **str** | Currency changed | [optional] 
**change** | **str** | Amount changed. Positive value means transferring in, while negative out | [optional] 
**balance** | **str** | Balance after change | [optional] 
**type** | **str** | Account change type; deprecated (see &#x60;code&#x60; for account change type encoding) | [optional] 
**code** | **str** | Account change code. See [Account book codes](https://www.gate.com/docs/developers/apiv4/en/#accountbook-code). | [optional] 
**text** | **str** | Additional information | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


