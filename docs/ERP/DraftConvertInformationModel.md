# Simplic.OxS.SDK.ERP.DraftConvertInformationModel
Represents the shared model for Simplic.OxS.ERP.DraftConvertInformation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**WasConverted** | **bool** | Gets or sets a value indicating whether this transaction is currently the result of a draft conversion. | [optional] 
**ConvertedDraftType** | [**TransactionTransactionTypeModel**](TransactionTransactionTypeModel.md) |  | [optional] 
**DraftSequenceNumber** | **string** | Gets or sets the sequence number of the draft transaction before converting the draft to a regular transaction. | [optional] 
**ConvertedDraftSequenceNumber** | **string** | Gets or sets the sequence number after converting the draft to a regular transaction. This number is reused when converting the same draft again after reverting. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

