# Simplic.OxS.SDK.ERP.TransactionElectronicInvoiceFieldsModel
Represents the transaction specific fields used when creating an electronic invoice.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BuyerReference** | **string** | Gets or sets the buyer reference (BT-10, e.g. Leitweg-ID).  If set, it is used instead of the buyer reference of the personal account. | [optional] 
**ProjectReference** | **string** | Gets or sets the project reference ID (BT-11). | [optional] 
**ProjectName** | **string** | Gets or sets the project name (BT-11). Falls back to the project reference ID if empty. | [optional] 
**ContractReference** | **string** | Gets or sets the contract reference (BT-12). | [optional] 
**PurchaseOrderReference** | **string** | Gets or sets the purchase order reference (BT-13), e.g. the order number of the buyer. | [optional] 
**DespatchAdviceReference** | **string** | Gets or sets the despatch advice reference (BT-16). | [optional] 
**BuyerAccountingReference** | **string** | Gets or sets the buyer accounting reference (BT-19). | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

