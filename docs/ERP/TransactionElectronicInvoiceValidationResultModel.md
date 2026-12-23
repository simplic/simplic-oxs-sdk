# Simplic.OxS.SDK.ERP.TransactionElectronicInvoiceValidationResultModel
Represents the shared model for the result of validating a transaction for electronic invoice creation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Errors** | [**List&lt;LocalizableErrorModel&gt;**](LocalizableErrorModel.md) | Gets or sets the list of validation errors. | [optional] 
**IsValid** | **bool?** | Gets or sets whether the transaction is valid for electronic invoice creation.  null &#x3D; not validated yet | [optional] 
**ValidationDateTime** | **DateTime?** | Gets or sets the point in time the validation was executed. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

