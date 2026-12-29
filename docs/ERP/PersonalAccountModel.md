# Simplic.OxS.SDK.ERP.PersonalAccountModel
Represents the shared model for Simplic.OxS.ERP.PersonalAccount.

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
**SaleTermsOfPayment** | [**TermsOfPaymentModel**](TermsOfPaymentModel.md) |  | [optional] 
**PurchaseTermsOfPayment** | [**TermsOfPaymentModel**](TermsOfPaymentModel.md) |  | [optional] 
**TaxGroup** | [**TaxGroupModel**](TaxGroupModel.md) |  | [optional] 
**PaymentMethod** | [**PaymentMethodSubsetModel**](PaymentMethodSubsetModel.md) |  | [optional] 
**PersonalAccountGroup** | [**PersonalAccountGroupSubsetModel**](PersonalAccountGroupSubsetModel.md) |  | [optional] 
**Currency** | [**CurrencySubsetModel**](CurrencySubsetModel.md) |  | [optional] 
**Addresses** | [**List&lt;PersonalAccountAddressModel&gt;**](PersonalAccountAddressModel.md) | Gets or sets the addresses.  A personal account can contain multiple addresses. | [optional] 
**BankAccounts** | [**List&lt;BankAccountModel&gt;**](BankAccountModel.md) | Gets or sets the bank accounts. | [optional] 
**CreateDateTime** | **DateTime** | Gets or sets the create date time. | [optional] 
**CreateUserId** | **Guid?** | Gets or sets the create user id. | [optional] 
**CreateUserName** | **string** | Gets or sets the create user name. | [optional] 
**UpdateDateTime** | **DateTime** | Gets or sets the update date time. | [optional] 
**UpdateUserId** | **Guid?** | Gets or sets the update user id. | [optional] 
**UpdateUserName** | **string** | Gets or sets the udate user name. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

