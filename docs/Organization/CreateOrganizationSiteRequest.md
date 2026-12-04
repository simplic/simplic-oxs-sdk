# Simplic.OxS.SDK.Organization.CreateOrganizationSiteRequest
Containing all information for creating an organization site

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Gets or sets the name of the organization site | [optional] 
**Address** | [**AddressModelRequest**](AddressModelRequest.md) |  | [optional] 
**Email** | **string** | Gets or sets the site contact email. | [optional] 
**PhoneNumber** | **string** | Gets or sets the site contact phone number. | [optional] 
**SepaCreditorIdentificationNumber** | **string** | Gets or sets the SEPA creditor identification number. | [optional] 
**BankAccounts** | [**List&lt;BankAccountModel&gt;**](BankAccountModel.md) | Gets or sets the bank accounts. | [optional] 
**TimeZoneId** | **string** | Gets or sets the id of the time zone of the organization site. Must be one of the ids  returned by the time zone endpoint. Defaults to the IANA id \&quot;Europe/Berlin\&quot; so it also  resolves on Linux based microservices. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

