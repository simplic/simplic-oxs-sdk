# Simplic.OxS.SDK.ERP.TransactionSubtypeModel
Represents the shared model for a transaction subtype.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Guid** | Gets or sets the ID. | [optional] 
**Code** | **string** | Gets or sets the code used to identify default transaction subtype documents when generating transactions from code.  Stable, human-readable identifier added specifically for referencing deployed documents from code. Unlike the runtime-generated Guid Id and dynamic int Number, this value is known at deployment time and never changes afterwards. | [optional] 
**Report** | [**TransactionSubtypeReportModel**](TransactionSubtypeReportModel.md) |  | [optional] 
**SequenceNumberRange** | [**TransactionSequenceNumberRangeModel**](TransactionSequenceNumberRangeModel.md) |  | [optional] 
**OutputQueue** | [**TransactionSubtypeOutputQueueModel**](TransactionSubtypeOutputQueueModel.md) |  | [optional] 
**CancellationTransactionType** | [**TransactionSubtypeCancellationTransactionType**](TransactionSubtypeCancellationTransactionType.md) |  | [optional] 
**Number** | **int** | Gets or sets a unique id. | [optional] 
**Name** | **string** | Gets or sets the subtype name. | [optional] 
**DocumentTitleTemplate** | **string** | Gets or sets the document title template. | [optional] 
**ArchiveMode** | **TransactionSubtypeArchiveMode** |  | [optional] 
**BarcodeTemplate** | **string** | Gets or sets the barcode template. | [optional] 
**UseNumberReservation** | **bool** | Gets or sets whether to use transaction number generation or not. | [optional] 
**CustomField2Template** | **string** | Gets or sets the template for the custom field 2 in a financial export. | [optional] 
**CustomField1Template** | **string** | Gets or sets the template for the custom field 1 in a financial export. | [optional] 
**BookingTextTemplate** | **string** | Gets or sets the template for the booking text. | [optional] 
**SummarizeBookings** | **bool** | Gets or sets whether to summarize datev bookings. | [optional] 
**AccountingExportGroup** | **string** | Gets or sets the accounting export group. | [optional] 
**DueDateMode** | **DueDateMode** |  | [optional] 
**TransactionNumberDateSource** | **TransactionNumberDateSourceType** |  | [optional] 
**ExportCostQuantity** | **ExportCostQuantityType** |  | [optional] 
**DisableElectronicInvoiceCreation** | **bool** | Gets or sets whether the creation of an electronic invoice (XRechnung XML) on print is disabled.  By default (&#x60;false&#x60;) an electronic invoice is created for each printed transaction. | [optional] 
**IsDeleted** | **bool** | Gets or sets the IsDeleted flag. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

