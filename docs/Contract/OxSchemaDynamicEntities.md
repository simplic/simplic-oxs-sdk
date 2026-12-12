# Simplic.OxS.SDK.Contract.OxSchemaDynamicEntities
What the schema document says of a service that has dynamic entities: entities its users define at run time, per organisation. Their ids are `<namespace>.<prefix><rest>`, which no entity the service declares in code has. They are not in the document's `types`; `GET /schema/entities` answers the calling organisation's.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarNamespace** | **string** | The first segment of every dynamic entity id of the service, e.g. &#x60;analytics&#x60; in &#x60;analytics.ds_trip_cost&#x60;. | 
**Prefix** | **string** | What the name of every dynamic entity of the service starts with, e.g. &#x60;ds_&#x60; in &#x60;analytics.ds_trip_cost&#x60;: a lower-case letter followed by lower-case letters, digits and &#x60;_&#x60;, at most 16 characters. No entity the service declares in code has a name under the namespace that starts with it, so an id that starts with &#x60;&lt;namespace&gt;.&lt;prefix&gt;&#x60; is a dynamic entity&#39;s. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

