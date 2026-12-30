# Simplic.OxS.SDK.ERP.ImportedInvoiceData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Number** | **string** |  | [optional] 
**InvoiceDate** | **DateTime?** |  | [optional] 
**DeliveryDate** | **DateTime?** |  | [optional] 
**BillingPeriod** | [**ImportedBillingPeriod**](ImportedBillingPeriod.md) |  | [optional] 
**Currency** | **CurrencyCode** |  | [optional] 
**Totals** | [**ImportedTotals**](ImportedTotals.md) |  | [optional] 
**BusinessProcess** | **string** |  | [optional] 
**ReferenceNumber** | **string** |  | [optional] 
**BuyerReference** | **string** |  | [optional] 
**Buyer** | [**ImportedParty**](ImportedParty.md) |  | [optional] 
**Seller** | [**ImportedParty**](ImportedParty.md) |  | [optional] 
**ShipTo** | [**ImportedParty**](ImportedParty.md) |  | [optional] 
**DebitorBankAccounts** | [**List&lt;BankAccount&gt;**](BankAccount.md) |  | [optional] 
**CreditorBankAccounts** | [**List&lt;BankAccount&gt;**](BankAccount.md) |  | [optional] 
**Notes** | **List&lt;string&gt;** |  | [optional] 
**PaymentMethod** | [**PaymentMethod**](PaymentMethod.md) |  | [optional] 
**TermsOfPayment** | [**TermsOfPayment**](TermsOfPayment.md) |  | [optional] 
**Taxes** | [**List&lt;ImportedTax&gt;**](ImportedTax.md) |  | [optional] 
**Type** | **InvoiceType** |  | [optional] 
**TextItems** | [**List&lt;ImportedInvoiceItemText&gt;**](ImportedInvoiceItemText.md) |  | [optional] 
**BillableItems** | [**List&lt;ImportedInvoiceItemBillable&gt;**](ImportedInvoiceItemBillable.md) |  | [optional] 
**DiscountsSurcharges** | [**List&lt;ImportedInvoiceDiscountSurcharge&gt;**](ImportedInvoiceDiscountSurcharge.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

