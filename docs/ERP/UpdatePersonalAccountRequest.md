# Simplic.OxS.SDK.ERP.UpdatePersonalAccountRequest
Represents a request to update a personal account.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Guid** | Gets or sets the ID. | [optional] 
**Number** | **string** | gets or sets the number. | [optional] 
**VatId** | **string** | Gets or sets the vat id. | [optional] 
**BuyerReference** | **string** | Gets or sets the buyer reference. | [optional] 
**UseBuyerReferenceAsLeitwegId** | **bool** | Gets or sets a value indicating whether the buyer reference should also be used as Leitweg-ID. | [optional] 
**SepaMandateReference** | **string** | Gets or sets the SEPA mandate reference. | [optional] 
**Type** | **string** | Gets or sets the personal account type. (creditor / debitor) | [optional] 
**CreditLimit** | [**CreditLimitModel**](CreditLimitModel.md) |  | [optional] 
**EInvoiceType** | **string** | Gets or sets the e-invoice type as open text (e.g. PDF, XML). | [optional] 
**AddressContactIds** | **List&lt;Guid&gt;** |  | [optional] 
**BankAccounts** | [**List&lt;BankAccountModel&gt;**](BankAccountModel.md) | Gets or sets the bank accounts.  &#x60;null&#x60; (omitted) keeps the stored bank accounts; an empty list clears them. | [optional] 
**SaleTermsOfPaymentId** | **Guid?** | Gets or sets the id of the sale terms of payment. | [optional] 
**PurchaseTermsOfPaymentId** | **Guid?** | Gets or sets the id of the purchase terms of payment. | [optional] 
**TaxGroupId** | **Guid?** | Gets or sets the id of the tax group. | [optional] 
**PaymentMethodId** | **Guid?** | Gets or sets the id of the payment method. | [optional] 
**PersonalAccountGroupId** | **Guid?** | Gets or sets the id of the personal account group. | [optional] 
**CurrencyId** | **Guid?** | Gets or sets the id of the currency. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

