# Simplic.OxS.SDK.ERP.InvoiceDataRequest
Represents the request object for the data contained in an electronic invoice.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Number** | **string** | Gets or sets the invoice number. | [optional] 
**InvoiceDate** | **DateTime** | Gets or sets the invoice date. | [optional] 
**DeliveryDate** | **DateTime** | Gets or sets the delivery date. | [optional] 
**BillingPeriod** | [**BillingPeriodRequest**](BillingPeriodRequest.md) |  | [optional] 
**Currency** | **CurrencyCode** |  | [optional] 
**BusinessProcess** | **string** | Gets or sets the business process. | [optional] 
**ReferenceNumber** | **string** | Gets or sets the reference number. | [optional] 
**BuyerReference** | **string** | Gets or sets the buyer reference.  This is where the Leitweg-ID for German public institution invoices needs to be passed.  See https://en.e-rechnung-bund.de/e-invoicing-faq/buyer-reference | [optional] 
**Buyer** | [**PartyRequest**](PartyRequest.md) |  | [optional] 
**Seller** | [**PartyRequest**](PartyRequest.md) |  | [optional] 
**DebitorBankAccounts** | [**List&lt;BankAccountRequest&gt;**](BankAccountRequest.md) | Gets or sets the debitor bank accounts. | [optional] 
**CreditorBankAccounts** | [**List&lt;BankAccountRequest&gt;**](BankAccountRequest.md) | Gets or sets the creditor bank accounts. | [optional] 
**Notes** | **List&lt;string&gt;** | Gets or sets the notes. | [optional] 
**PaymentMethod** | [**ElectronicInvoicingPaymentMethodRequest**](ElectronicInvoicingPaymentMethodRequest.md) |  | [optional] 
**TermsOfPayment** | [**ElectronicInvoicingTermsOfPaymentRequest**](ElectronicInvoicingTermsOfPaymentRequest.md) |  | [optional] 
**Taxes** | [**List&lt;TaxRequest&gt;**](TaxRequest.md) | Gets or sets the taxes. | [optional] 
**Type** | **InvoiceType** |  | [optional] 
**Items** | [**List&lt;InvoiceItemRequest&gt;**](InvoiceItemRequest.md) | Gets or sets the set of invoice items. | [optional] 
**AdditionalReferencedDocuments** | [**List&lt;AdditionalReferencedDocumentRequest&gt;**](AdditionalReferencedDocumentRequest.md) | Gets or sets the set of additional referenced documents. | [optional] 
**InvoiceReferencedDocument** | [**InvoiceReferencedDocumentRequest**](InvoiceReferencedDocumentRequest.md) |  | [optional] 
**ProjectReference** | **string** | Gets or sets the project reference ID (BT-11). | [optional] 
**ProjectName** | **string** | Gets or sets the project name (BT-11). Falls back to the project reference if not set. | [optional] 
**ContractReference** | **string** | Gets or sets the contract reference (BT-12). | [optional] 
**PurchaseOrderReference** | **string** | Gets or sets the purchase order reference (BT-13). | [optional] 
**DespatchAdviceReference** | **string** | Gets or sets the despatch advice reference (BT-16). | [optional] 
**BuyerAccountingReference** | **string** | Gets or sets the buyer accounting reference (BT-19). | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

