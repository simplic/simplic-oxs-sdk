# Simplic.OxS.SDK.Contract.UpdateOrderRequest
Represents a request to update an order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Number** | **string** | Gets or sets the number. | [optional] 
**Date** | **DateTime?** | Gets or sets the date of the order. | [optional] 
**ContractId** | **Guid?** | Gets or sets the id of the referenced contract. | [optional] 
**ContractNumber** | **string** | Gets or sets the number of the referenced contract. | [optional] 
**ProjectId** | **Guid?** | Gets or sets the project id.  References projects like e.g. construction sites. | [optional] 
**ProjectName** | **string** | Gets or sets the name of the referenced project. | [optional] 
**Customer** | [**BillableContactRequestModel**](BillableContactRequestModel.md) |  | [optional] 
**Reference** | **string** | Gets or sets the reference of the order. | [optional] 
**Notes** | **string** | Gets or sets the notes of the order. | [optional] 
**SourceId** | **Guid?** | Gets or sets the id of the source. | [optional] 
**DepartmentId** | **Guid?** | Gets or sets the department id. | [optional] 
**ContactPerson** | [**OrderContactPersonModel**](OrderContactPersonModel.md) |  | [optional] 
**Items** | [**List&lt;OrderItemRequestModel&gt;**](OrderItemRequestModel.md) | Gets or sets the items of the order. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

