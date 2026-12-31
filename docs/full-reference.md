# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [api/listing/listing.proto](#api_listing_listing-proto)
    - [Attribute](#listing_api-Attribute)
    - [Attribute.Money](#listing_api-Attribute-Money)
    - [Attribute.MultiObject](#listing_api-Attribute-MultiObject)
    - [Attribute.MultiObject.Item](#listing_api-Attribute-MultiObject-Item)
    - [Attribute.MultiObject.Item.PropertiesEntry](#listing_api-Attribute-MultiObject-Item-PropertiesEntry)
    - [Attribute.MultiText](#listing_api-Attribute-MultiText)
    - [Attribute.NumericWithUnits](#listing_api-Attribute-NumericWithUnits)
    - [Attribute.Value](#listing_api-Attribute-Value)
    - [Listing](#listing_api-Listing)
    - [Listing.ProductData](#listing_api-Listing-ProductData)
    - [Metafield](#listing_api-Metafield)
    - [PivotOption](#listing_api-PivotOption)
    - [PivotOptionValue](#listing_api-PivotOptionValue)
    - [Variant](#listing_api-Variant)
    - [Variant.Attributes](#listing_api-Variant-Attributes)
    - [Variant.Attributes.CatalogValuesEntry](#listing_api-Variant-Attributes-CatalogValuesEntry)
    - [Variant.Inventory](#listing_api-Variant-Inventory)
    - [Variant.Inventory.WarehouseQuantity](#listing_api-Variant-Inventory-WarehouseQuantity)
    - [Variant.Pricing](#listing_api-Variant-Pricing)
    - [Variant.Pricing.ScheduledSale](#listing_api-Variant-Pricing-ScheduledSale)
    - [Variant.SettingsEntry](#listing_api-Variant-SettingsEntry)
  
    - [Attribute.Source](#listing_api-Attribute-Source)
  
- [api/listing/sales_channel_service.proto](#api_listing_sales_channel_service-proto)
    - [DeleteConfigurationRequest](#listing_api-DeleteConfigurationRequest)
    - [DeleteConfigurationResponse](#listing_api-DeleteConfigurationResponse)
    - [InitiateIngestionRequest](#listing_api-InitiateIngestionRequest)
    - [InitiateIngestionResponse](#listing_api-InitiateIngestionResponse)
    - [StorefrontStatusRequest](#listing_api-StorefrontStatusRequest)
    - [StorefrontStatusResponse](#listing_api-StorefrontStatusResponse)
    - [StorefrontStatusResponse.Check](#listing_api-StorefrontStatusResponse-Check)
  
    - [StorefrontStatusResponse.CheckState](#listing_api-StorefrontStatusResponse-CheckState)
  
    - [SalesChannelService](#listing_api-SalesChannelService)
  
- [api/listing/service.proto](#api_listing_service-proto)
    - [BeginIngestionRequest](#listing_api-BeginIngestionRequest)
    - [BeginIngestionResponse](#listing_api-BeginIngestionResponse)
    - [CategoryForSKURequest](#listing_api-CategoryForSKURequest)
    - [CategoryForSKUResponse](#listing_api-CategoryForSKUResponse)
    - [CreateSubmissionsRequest](#listing_api-CreateSubmissionsRequest)
    - [CreateSubmissionsResponse](#listing_api-CreateSubmissionsResponse)
    - [EndIngestionRequest](#listing_api-EndIngestionRequest)
    - [EndIngestionResponse](#listing_api-EndIngestionResponse)
    - [Error](#listing_api-Error)
    - [GetBySKURequest](#listing_api-GetBySKURequest)
    - [GetRequest](#listing_api-GetRequest)
    - [GetStorefrontValidValuesRequest](#listing_api-GetStorefrontValidValuesRequest)
    - [GetStorefrontValidValuesResponse](#listing_api-GetStorefrontValidValuesResponse)
    - [GetStorefrontValidValuesResponse.SpecIdToValidValuesEntry](#listing_api-GetStorefrontValidValuesResponse-SpecIdToValidValuesEntry)
    - [GetStorefrontValidValuesResponse.ValidValues](#listing_api-GetStorefrontValidValuesResponse-ValidValues)
    - [GetVariantRequest](#listing_api-GetVariantRequest)
    - [ListInventoryDriftRequest](#listing_api-ListInventoryDriftRequest)
    - [ListInventorySinceRequest](#listing_api-ListInventorySinceRequest)
    - [ListListingsResponse](#listing_api-ListListingsResponse)
    - [ListSinceRequest](#listing_api-ListSinceRequest)
    - [ListSkusResponse](#listing_api-ListSkusResponse)
    - [ListVariantsResponse](#listing_api-ListVariantsResponse)
    - [RecordProductDataNotSentRequest](#listing_api-RecordProductDataNotSentRequest)
    - [RecordProductDataNotSentResponse](#listing_api-RecordProductDataNotSentResponse)
    - [ReplaceErrorsRequest](#listing_api-ReplaceErrorsRequest)
    - [ReplaceErrorsResponse](#listing_api-ReplaceErrorsResponse)
    - [RequestIngestionRequest](#listing_api-RequestIngestionRequest)
    - [RequestIngestionRequest.Variant](#listing_api-RequestIngestionRequest-Variant)
    - [RequestIngestionResponse](#listing_api-RequestIngestionResponse)
    - [SetInventorySubmissionDetailsRequest](#listing_api-SetInventorySubmissionDetailsRequest)
    - [SetInventorySubmissionDetailsResponse](#listing_api-SetInventorySubmissionDetailsResponse)
    - [SetStorefrontValidValuesRequest](#listing_api-SetStorefrontValidValuesRequest)
    - [SetStorefrontValidValuesResponse](#listing_api-SetStorefrontValidValuesResponse)
    - [SkuListing](#listing_api-SkuListing)
    - [UpdateChannelListingIDRequest](#listing_api-UpdateChannelListingIDRequest)
    - [UpdateChannelListingIDResponse](#listing_api-UpdateChannelListingIDResponse)
    - [UpdateStatusRequest](#listing_api-UpdateStatusRequest)
    - [UpdateStatusResponse](#listing_api-UpdateStatusResponse)
    - [UpdateSubmissionRequest](#listing_api-UpdateSubmissionRequest)
    - [UpdateSubmissionRequest.MetadataEntry](#listing_api-UpdateSubmissionRequest-MetadataEntry)
  
    - [Error.Severity](#listing_api-Error-Severity)
    - [Error.Type](#listing_api-Error-Type)
    - [StandardStatus](#listing_api-StandardStatus)
    - [UpdateSubmissionRequest.Status](#listing_api-UpdateSubmissionRequest-Status)
  
    - [ListingService](#listing_api-ListingService)
  
- [api/listing/settings.proto](#api_listing_settings-proto)
    - [Settings](#listing_api-Settings)
  
- [api/listing/submission.proto](#api_listing_submission-proto)
    - [Submission](#listing_api-Submission)
    - [Submission.MetadataEntry](#listing_api-Submission-MetadataEntry)
  
- [api/listing/taxonomy.proto](#api_listing_taxonomy-proto)
    - [AttributeSpec](#listing_api-AttributeSpec)
    - [AttributeSpec.ObjectFieldSpec](#listing_api-AttributeSpec-ObjectFieldSpec)
    - [AttributeSpec.ObjectFieldSpecsEntry](#listing_api-AttributeSpec-ObjectFieldSpecsEntry)
    - [AttributeSpec.ObjectSpecEntry](#listing_api-AttributeSpec-ObjectSpecEntry)
    - [ProductType](#listing_api-ProductType)
  
    - [AttributeSpec.Classification](#listing_api-AttributeSpec-Classification)
    - [AttributeSpec.Level](#listing_api-AttributeSpec-Level)
    - [AttributeSpec.Type](#listing_api-AttributeSpec-Type)
    - [AttributeSpec.Usage](#listing_api-AttributeSpec-Usage)
  
- [api/listing/taxonomy_service.proto](#api_listing_taxonomy_service-proto)
    - [AttributeSpecRequest](#listing_api-AttributeSpecRequest)
    - [CreateAttributeSpecRequest](#listing_api-CreateAttributeSpecRequest)
    - [CreateProductTypeRequest](#listing_api-CreateProductTypeRequest)
    - [CreateProductTypeResponse](#listing_api-CreateProductTypeResponse)
    - [DeleteAttributeSpecRequest](#listing_api-DeleteAttributeSpecRequest)
    - [DeleteAttributeSpecResponse](#listing_api-DeleteAttributeSpecResponse)
    - [DeleteProductTypeRequest](#listing_api-DeleteProductTypeRequest)
    - [DeleteProductTypeResponse](#listing_api-DeleteProductTypeResponse)
    - [ListAttributeSpecsRequest](#listing_api-ListAttributeSpecsRequest)
    - [ListAttributeSpecsResponse](#listing_api-ListAttributeSpecsResponse)
    - [ListProductTypesRequest](#listing_api-ListProductTypesRequest)
    - [ListProductTypesResponse](#listing_api-ListProductTypesResponse)
    - [UpdateAttributeSpecRequest](#listing_api-UpdateAttributeSpecRequest)
  
    - [TaxonomyService](#listing_api-TaxonomyService)
  
- [api/orders/orders_service.proto](#api_orders_orders_service-proto)
    - [CancelItemsRequest](#orders_api-CancelItemsRequest)
    - [CancelItemsRequest.CancelQuantitiesEntry](#orders_api-CancelItemsRequest-CancelQuantitiesEntry)
    - [CancelItemsResponse](#orders_api-CancelItemsResponse)
    - [CancelledOrder](#orders_api-CancelledOrder)
    - [CancelledOrderLineItem](#orders_api-CancelledOrderLineItem)
    - [GetOrderRequest](#orders_api-GetOrderRequest)
    - [GetOrderResponse](#orders_api-GetOrderResponse)
    - [ListCancelledOrdersRequest](#orders_api-ListCancelledOrdersRequest)
    - [ListCancelledOrdersResponse](#orders_api-ListCancelledOrdersResponse)
    - [ListShippedOrdersRequest](#orders_api-ListShippedOrdersRequest)
    - [ListShippedOrdersResponse](#orders_api-ListShippedOrdersResponse)
    - [ShippedOrder](#orders_api-ShippedOrder)
    - [ShippedOrderLineItem](#orders_api-ShippedOrderLineItem)
    - [ShippedOrderPackage](#orders_api-ShippedOrderPackage)
    - [ShippedOrderPackageItem](#orders_api-ShippedOrderPackageItem)
  
    - [OrdersService](#orders_api-OrdersService)
  
- [Scalar Value Types](#scalar-value-types)



<a name="api_listing_listing-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/listing/listing.proto



<a name="listing_api-Attribute"></a>

### Attribute
Attribute has data that describes a Listing or a Listing&#39;s Variants


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| text_value | [string](#string) |  |  |
| numeric_value | [double](#double) |  |  |
| numeric_with_units_value | [Attribute.NumericWithUnits](#listing_api-Attribute-NumericWithUnits) |  |  |
| multi_text_value | [Attribute.MultiText](#listing_api-Attribute-MultiText) |  |  |
| money_value | [Attribute.Money](#listing_api-Attribute-Money) |  |  |
| multi_object_value | [Attribute.MultiObject](#listing_api-Attribute-MultiObject) |  |  |
| version_id | [string](#string) |  |  |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| submitted_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| source | [Attribute.Source](#listing_api-Attribute-Source) |  |  |






<a name="listing_api-Attribute-Money"></a>

### Attribute.Money
Money supports values like with amount and currency_code


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| amount | [string](#string) |  |  |
| currency_code | [string](#string) |  |  |






<a name="listing_api-Attribute-MultiObject"></a>

### Attribute.MultiObject
Object supports a set of keys and values


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| items | [Attribute.MultiObject.Item](#listing_api-Attribute-MultiObject-Item) | repeated |  |






<a name="listing_api-Attribute-MultiObject-Item"></a>

### Attribute.MultiObject.Item



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| properties | [Attribute.MultiObject.Item.PropertiesEntry](#listing_api-Attribute-MultiObject-Item-PropertiesEntry) | repeated |  |






<a name="listing_api-Attribute-MultiObject-Item-PropertiesEntry"></a>

### Attribute.MultiObject.Item.PropertiesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [Attribute.Value](#listing_api-Attribute-Value) |  |  |






<a name="listing_api-Attribute-MultiText"></a>

### Attribute.MultiText
MultiText supports a value that has multiple sub-values
(e.g. bullet points)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [string](#string) | repeated |  |






<a name="listing_api-Attribute-NumericWithUnits"></a>

### Attribute.NumericWithUnits
NumericWithUnits supports values like 1 lb


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| numeric | [double](#double) |  |  |
| units | [string](#string) |  |  |






<a name="listing_api-Attribute-Value"></a>

### Attribute.Value



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| text_value | [string](#string) |  |  |
| numeric_value | [double](#double) |  |  |
| numeric_with_units_value | [Attribute.NumericWithUnits](#listing_api-Attribute-NumericWithUnits) |  |  |
| multi_text_value | [Attribute.MultiText](#listing_api-Attribute-MultiText) |  |  |
| money_value | [Attribute.Money](#listing_api-Attribute-Money) |  |  |
| multi_object_value | [Attribute.MultiObject](#listing_api-Attribute-MultiObject) |  |  |






<a name="listing_api-Listing"></a>

### Listing
Listing is a representation of a product to be sold on a Channel
LATER: comment this more


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| sku | [string](#string) |  | A SKU to represent the entire listing (this is usually a value that is different than any of the SKUs of the Variants) |
| product_data | [Listing.ProductData](#listing_api-Listing-ProductData) |  |  |
| variants | [Variant](#listing_api-Variant) | repeated |  |
| created_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |






<a name="listing_api-Listing-ProductData"></a>

### Listing.ProductData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| enabled | [bool](#bool) |  |  |
| category_id | [string](#string) |  |  |
| product_type_id | [string](#string) |  |  |
| pivot_attributes | [string](#string) | repeated |  |
| attributes | [Attribute](#listing_api-Attribute) | repeated |  |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| swatch_image_attribute_id | [string](#string) | repeated | Channel aspect id(s) whose values drive per-variant images (e.g. eBay variesBy.aspectsImageVariesBy); empty means infer. Per ZEN-3240. |
| standalone_variants | [bool](#bool) |  | Each variant publishes as its own item, not as a variation family: the listing is a split with no pivots left. Per ZEN-5811. |
| base_listing_sku | [string](#string) |  | The Product Group&#39;s own listing SKU, which an earlier publish may have used as the variation parent. Set on a listing that submits no parent: a standalone split, or a split with one variant. |
| retire_base_parent | [bool](#bool) |  | base_listing_sku is safe to delete: no other split still uses it as its parent. When false the channel only unlinks this listing&#39;s items from it. Per ZEN-6076. |
| pivot_options | [PivotOption](#listing_api-PivotOption) | repeated | The pivots this listing still varies by, as a storefront shows them to shoppers. Set for BigCommerce and Shopify only. Per ZEN-6639. |
| split | [bool](#bool) |  | This listing is one of its Product Group&#39;s splits, the one that kept the unsplit listing&#39;s id included. Per ZEN-7092. |
| metafields | [Metafield](#listing_api-Metafield) | repeated | Shopify metafield values, built from the storefront&#39;s metafield specs. Set for Shopify only. Per ZEN-6876. |
| clashing_group_skus | [string](#string) | repeated | One SKU from each other multi-SKU listing on this storefront that publishes under this listing&#39;s sku, at most 5. Set on read by Get and GetBySKU. Non-empty means the channel sends no parent and links no variant to one. Per ZEN-11637. protolint:disable:next REPEATED_FIELD_NAMES_PLURALIZED |






<a name="listing_api-Metafield"></a>

### Metafield
Metafield is one Shopify metafield value, built from a storefront
metafield spec.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| namespace | [string](#string) |  |  |
| key | [string](#string) |  | The spec&#39;s key, else its display name. |
| type | [string](#string) |  | Shopify&#39;s value type, such as &#34;list.single_line_text_field&#34;. |
| value | [string](#string) |  | A list.* value is a JSON array. A reference is the merchant&#39;s raw label: the Shopify service resolves it against the live shop. |
| sku | [string](#string) |  | The variant&#39;s listing SKU. Empty for a product metafield. |






<a name="listing_api-PivotOption"></a>

### PivotOption
PivotOption is one pivot a listing varies by, as a storefront shows it:
a BigCommerce option or a Shopify option.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attribute_id | [string](#string) |  | The catalog pivot attribute spec id. |
| display_name | [string](#string) |  | The alias when set, else attribute_id title-cased with &#34;_&#34; as a space. |
| alias | [string](#string) |  | The merchant&#39;s own name for the pivot, unformatted. Empty when unset. |
| sort_order | [int32](#int32) |  | 1-based position among all of the Product Group&#39;s pivots, split ones included. |
| display_type | [string](#string) |  | &#34;swatch&#34; for the group&#39;s swatch attribute, else the storefront&#39;s option_type setting, else &#34;dropdown&#34;. |
| values | [PivotOptionValue](#listing_api-PivotOptionValue) | repeated |  |






<a name="listing_api-PivotOptionValue"></a>

### PivotOptionValue
PivotOptionValue is one value of a PivotOption.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| label | [string](#string) |  | Labels are case-folded across every option: the first casing seen wins. |
| sort_order | [int32](#int32) |  | 1-based, in variant order. |
| swatch_image_url | [string](#string) |  | Set on a swatch option only: the variant&#39;s swatch image, else its primary image. |
| skus | [string](#string) | repeated | The listing SKUs that carry this value. |






<a name="listing_api-Variant"></a>

### Variant
Variant is a representation of a specific SKU in a listing
LATER: comment this more


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |
| channel_id | [string](#string) |  |  |
| settings | [Variant.SettingsEntry](#listing_api-Variant-SettingsEntry) | repeated | Any Integration-level Settings will be merged with Variant-level Settings to produce these Settings. |
| inventory | [Variant.Inventory](#listing_api-Variant-Inventory) |  | LATER: do we need desired_status / intended action? |
| identifiers | [Variant.Attributes](#listing_api-Variant-Attributes) |  |  |
| product_data | [Variant.Attributes](#listing_api-Variant-Attributes) |  |  |
| pricing | [Variant.Pricing](#listing_api-Variant-Pricing) |  |  |
| logistics | [Variant.Attributes](#listing_api-Variant-Attributes) |  |  |






<a name="listing_api-Variant-Attributes"></a>

### Variant.Attributes
Attributes is a container for a list of attributes of a similar
classification


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| enabled | [bool](#bool) |  |  |
| attributes | [Attribute](#listing_api-Attribute) | repeated |  |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| catalog_values | [Variant.Attributes.CatalogValuesEntry](#listing_api-Variant-Attributes-CatalogValuesEntry) | repeated | Catalog input for each attribute whose sent value Zentail changed on the way out, keyed by attribute id. &#34;&#34; means the catalog was blank. No entry means Zentail recorded no change. That is not proof the sent value is the catalog&#39;s: listing does not compare overrides, attributes built from several catalog fields, or non-text values. A pivot whose value Zentail&#39;s value map refused has an entry and no attribute. |






<a name="listing_api-Variant-Attributes-CatalogValuesEntry"></a>

### Variant.Attributes.CatalogValuesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |






<a name="listing_api-Variant-Inventory"></a>

### Variant.Inventory
Inventory contains information about the availability of this variant


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| enabled | [bool](#bool) |  |  |
| total_quantity | [int64](#int64) |  | total_quantity should be the sum of merchant_fulfillable_inventory and storefront_fulfillable_quantity |
| merchant_fulfillable_quantity | [int64](#int64) |  |  |
| merchant_fulfillable_warehouse_quantities | [Variant.Inventory.WarehouseQuantity](#listing_api-Variant-Inventory-WarehouseQuantity) | repeated |  |
| storefront_fulfillable_quantity | [int64](#int64) |  |  |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| restock_quantity | [int64](#int64) |  | 6 held updated_externally_at, removed unreserved in 0c20d11: skip it. restock_quantity is the units Amazon may sell before they arrive. |
| restock_date | [google.type.Date](#google-type-Date) |  | restock_date is the day they are due. Unset means no restock. |






<a name="listing_api-Variant-Inventory-WarehouseQuantity"></a>

### Variant.Inventory.WarehouseQuantity



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| warehouse_id | [string](#string) |  |  |
| quantity | [int64](#int64) |  |  |






<a name="listing_api-Variant-Pricing"></a>

### Variant.Pricing
Pricing is a container for a list of pricing attributes as well as
structured information about scheduled sales


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| enabled | [bool](#bool) |  |  |
| attributes | [Attribute](#listing_api-Attribute) | repeated |  |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| sales | [Variant.Pricing.ScheduledSale](#listing_api-Variant-Pricing-ScheduledSale) | repeated |  |
| currency | [string](#string) |  | currency is the ISO 4217 code of the storefront&#39;s prices. Blank reads as USD. |
| reprice | [bool](#bool) |  | reprice marks a SKU whose latest pricing change on this storefront is an exchange-rate re-price. amazon sends these on a slower write lane. |






<a name="listing_api-Variant-Pricing-ScheduledSale"></a>

### Variant.Pricing.ScheduledSale



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| strike_through_price | [double](#double) |  |  |
| sale_price | [double](#double) |  |  |
| start_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| end_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |






<a name="listing_api-Variant-SettingsEntry"></a>

### Variant.SettingsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 


<a name="listing_api-Attribute-Source"></a>

### Attribute.Source
Source says where the value came from. Mirrors etp-proto&#39;s Attribute.Source.

| Name | Number | Description |
| ---- | ------ | ----------- |
| SOURCE_UNSPECIFIED | 0 |  |
| SOURCE_MAPPED_FROM_CODEC | 1 |  |
| SOURCE_ATTRIBUTE_OVERRIDE | 2 |  |
| SOURCE_ATTRIBUTE_DEFAULT_VALUE | 3 |  |


 

 

 



<a name="api_listing_sales_channel_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/listing/sales_channel_service.proto



<a name="listing_api-DeleteConfigurationRequest"></a>

### DeleteConfigurationRequest
DeleteConfigurationRequest is the request for the DeleteConfiguration RPC


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| storefront_id | [string](#string) |  |  |






<a name="listing_api-DeleteConfigurationResponse"></a>

### DeleteConfigurationResponse
DeleteConfigurationResponse is the response for the DeleteConfiguration RPC






<a name="listing_api-InitiateIngestionRequest"></a>

### InitiateIngestionRequest
InitiateIngestionRequest is the request for the InitiateIngestion RPC


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| storefront_id | [string](#string) |  |  |
| skus | [string](#string) | repeated |  |
| auto_apply_ingestion_plan | [bool](#bool) |  |  |






<a name="listing_api-InitiateIngestionResponse"></a>

### InitiateIngestionResponse
InitiateIngestionResponse is the response for the InitiateIngestion RPC






<a name="listing_api-StorefrontStatusRequest"></a>

### StorefrontStatusRequest
StorefrontStatusRequest is the request for the StorefrontStatus RPC


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| storefront_id | [string](#string) |  |  |






<a name="listing_api-StorefrontStatusResponse"></a>

### StorefrontStatusResponse
StorefrontStatusResponse contains the results of all diagnostic checks


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| checks | [StorefrontStatusResponse.Check](#listing_api-StorefrontStatusResponse-Check) | repeated |  |






<a name="listing_api-StorefrontStatusResponse-Check"></a>

### StorefrontStatusResponse.Check



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| state | [StorefrontStatusResponse.CheckState](#listing_api-StorefrontStatusResponse-CheckState) |  |  |
| state_short_description | [string](#string) |  |  |
| details | [string](#string) |  |  |





 


<a name="listing_api-StorefrontStatusResponse-CheckState"></a>

### StorefrontStatusResponse.CheckState
CheckState represents the result state of a diagnostic check

| Name | Number | Description |
| ---- | ------ | ----------- |
| CHECK_STATE_UNSPECIFIED | 0 |  |
| CHECK_STATE_PASS | 1 |  |
| CHECK_STATE_FAIL | 2 |  |
| CHECK_STATE_WARNING | 3 |  |


 

 


<a name="listing_api-SalesChannelService"></a>

### SalesChannelService
SalesChannelService is the set of callbacks a sales channel integration serves on
its own host, for Zentail to call.

Authentication: Zentail signs every call it makes to a partner host with
HMAC-SHA256, keyed with the application&#39;s callback signing secret. Zentail does
not call these endpoints yet; once it does, every call carries two headers:

  - X-Zentail-Timestamp: the Unix time in seconds when Zentail signed the call.
  - X-Zentail-Signature: v1=&lt;lowercase hex HMAC-SHA256 of the signing string&gt;.
    While a secret is being rotated it holds one comma-separated v1= value per
    active secret, and a call is genuine if any one of them matches.

The signing string is four parts joined by a single &#34;\n&#34;: the timestamp header
value, the HTTP method in upper case, the request path and query exactly as sent,
and the raw request body. GET and DELETE send an empty body, so their signing
string ends in &#34;\n&#34;. The method and path are signed because two of the three
callbacks carry the storefront only in the path.

A partner rejects a call whose signature does not match, or whose timestamp is
more than 300 seconds from its own clock, with HTTP 401 and a google.rpc.Status
of code 16 (UNAUTHENTICATED). The full guide:
https://developer.zentail.com/sales-channel-integration/callbacks/

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| InitiateIngestion | [InitiateIngestionRequest](#listing_api-InitiateIngestionRequest) | [InitiateIngestionResponse](#listing_api-InitiateIngestionResponse) |  |
| StorefrontStatus | [StorefrontStatusRequest](#listing_api-StorefrontStatusRequest) | [StorefrontStatusResponse](#listing_api-StorefrontStatusResponse) | StorefrontStatus returns the current status of a storefront as a series of diagnostic checks |
| DeleteConfiguration | [DeleteConfigurationRequest](#listing_api-DeleteConfigurationRequest) | [DeleteConfigurationResponse](#listing_api-DeleteConfigurationResponse) | DeleteConfiguration tells the sales channel to delete (deactivate) the storefront&#39;s integration configuration, e.g. when the storefront is disconnected in Zentail. |

 



<a name="api_listing_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/listing/service.proto



<a name="listing_api-BeginIngestionRequest"></a>

### BeginIngestionRequest
BeginIngestionRequest is used to initiate the ingestion of listings


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| expected_num_listings | [int64](#int64) |  |  |
| auto_apply_ingestion_plan | [bool](#bool) |  |  |






<a name="listing_api-BeginIngestionResponse"></a>

### BeginIngestionResponse
BeginIngestionResponse is used to return the response of the BeginIngestion






<a name="listing_api-CategoryForSKURequest"></a>

### CategoryForSKURequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |






<a name="listing_api-CategoryForSKUResponse"></a>

### CategoryForSKUResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| category_id | [string](#string) |  |  |






<a name="listing_api-CreateSubmissionsRequest"></a>

### CreateSubmissionsRequest
CreateSubmissionsRequest is used to replace all submissions for the given
type and sku


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| submissions | [Submission](#listing_api-Submission) | repeated |  |






<a name="listing_api-CreateSubmissionsResponse"></a>

### CreateSubmissionsResponse
CreateSubmissionsResponse contains the submissions created


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| submissions | [Submission](#listing_api-Submission) | repeated |  |






<a name="listing_api-EndIngestionRequest"></a>

### EndIngestionRequest
EndIngestionRequest is used to end the ingestion of Listings


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| actual_num_listings | [int64](#int64) |  |  |






<a name="listing_api-EndIngestionResponse"></a>

### EndIngestionResponse
EndIngestionResponse is used to return the response of the EndIngestion






<a name="listing_api-Error"></a>

### Error



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attribute_ids | [string](#string) | repeated | One or more attributes that this error applies to |
| severity | [Error.Severity](#listing_api-Error-Severity) |  |  |
| type | [Error.Type](#listing_api-Error-Type) |  |  |
| message | [string](#string) |  | Message is required if Type is TYPE_OTHER or TYPE_TOO_MANY_VALUES |
| error_sentence | [string](#string) |  | One plain sentence for the merchant saying what is wrong. Optional. Don&#39;t say who is fixing it: listing adds that when it serves the error. When it is empty, listing shows message to the merchant. Mirrors error_sentence on etp-proto&#39;s AttributeError. |






<a name="listing_api-GetBySKURequest"></a>

### GetBySKURequest
GetBySKURequest is the request object for the GetBySKU method


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |






<a name="listing_api-GetRequest"></a>

### GetRequest
GetRequest is the request object for the Get method


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| listing_id | [string](#string) |  |  |






<a name="listing_api-GetStorefrontValidValuesRequest"></a>

### GetStorefrontValidValuesRequest
GetStorefrontValidValuesRequest reads the valid values stored for an
attribute spec whose valid values are unique to each storefront instance.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| account_id | [int64](#int64) |  |  |
| storefront_id | [int64](#int64) |  |  |
| spec_ids | [string](#string) | repeated | Limits the read to these attribute specs. Empty returns every spec that has values stored for the storefront. |






<a name="listing_api-GetStorefrontValidValuesResponse"></a>

### GetStorefrontValidValuesResponse
GetStorefrontValidValuesResponse holds the stored valid values keyed by
attribute spec id. A storefront that has never been synced returns an empty
map rather than an error, and a spec with no stored values is absent.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| spec_id_to_valid_values | [GetStorefrontValidValuesResponse.SpecIdToValidValuesEntry](#listing_api-GetStorefrontValidValuesResponse-SpecIdToValidValuesEntry) | repeated |  |






<a name="listing_api-GetStorefrontValidValuesResponse-SpecIdToValidValuesEntry"></a>

### GetStorefrontValidValuesResponse.SpecIdToValidValuesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [GetStorefrontValidValuesResponse.ValidValues](#listing_api-GetStorefrontValidValuesResponse-ValidValues) |  |  |






<a name="listing_api-GetStorefrontValidValuesResponse-ValidValues"></a>

### GetStorefrontValidValuesResponse.ValidValues
ValidValues holds one attribute spec&#39;s valid values.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| valid_values | [string](#string) | repeated |  |






<a name="listing_api-GetVariantRequest"></a>

### GetVariantRequest
GetVariantRequest is the request object for the GetVariant method


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |






<a name="listing_api-ListInventoryDriftRequest"></a>

### ListInventoryDriftRequest
ListInventoryDriftRequest is the request object for
ListSkusWithInventoryDrift. Both durations are tuning knobs for the caller&#39;s
poll cadence, so they travel on the request rather than being fixed here.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| stable_for | [google.protobuf.Duration](#google-protobuf-Duration) |  | Only report a variant whose intended quantity has been unchanged for at least this long, so the reconciler does not duplicate a push the live inventory poller already has in flight. Defaults to 15 minutes. |
| failure_backoff | [google.protobuf.Duration](#google-protobuf-Duration) |  | How long to leave a variant alone after a failed submission attempt. The submissions table keeps only the latest attempt per variant, so there is no attempt count to cap; this bounds the retry rate instead, and a listing the channel will never accept re-reports once per interval rather than every cycle. Defaults to 24 hours. |






<a name="listing_api-ListInventorySinceRequest"></a>

### ListInventorySinceRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| since | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| cursor | [string](#string) |  |  |






<a name="listing_api-ListListingsResponse"></a>

### ListListingsResponse
ListListingsResponse is the response object containing a list of Listings


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| listings | [Listing](#listing_api-Listing) | repeated |  |
| next_page_cursor | [string](#string) |  | The cursor token for the next page of results. If empty, there are no more results. |






<a name="listing_api-ListSinceRequest"></a>

### ListSinceRequest
ListSinceRequestRequest is the request object for the ListSinceRequest method


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| since | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| cursor | [string](#string) |  |  |






<a name="listing_api-ListSkusResponse"></a>

### ListSkusResponse
ListSkusResponse is the response object containing the SKUs of variants with
updated inventory.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| skus | [string](#string) | repeated |  |
| next_page_cursor | [string](#string) |  | The cursor token for the next page of results. If empty, there are no more results. |
| drift_listings | [SkuListing](#listing_api-SkuListing) | repeated | The same variants as `skus`, same length and same order, each paired with its listing. Populated only by ListSkusWithInventoryDrift, and additive on purpose: `skus` stays authoritative, so the shipped Amazon reconciler that reads only `skus` needs no change (ZEN-4477).

A variant whose listing cannot be resolved is still reported, with an empty listing_id, because dropping it would silently skip a drifted SKU. Group those separately rather than pooling them under one empty key.

Treat a non-empty `skus` with an empty `drift_listings` as an error, never as &#34;no work&#34;. That is exactly what a consumer deployed ahead of the server populating this field would see, and cross-repo deploy order cannot be enforced (ZEN-4161). |






<a name="listing_api-ListVariantsResponse"></a>

### ListVariantsResponse
ListVariantsResponse is the response object containing a list of Variants


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| variants | [Variant](#listing_api-Variant) | repeated |  |
| next_page_cursor | [string](#string) |  | The cursor token for the next page of results. If empty, there are no more results. |






<a name="listing_api-RecordProductDataNotSentRequest"></a>

### RecordProductDataNotSentRequest
RecordProductDataNotSentRequest names listings whose product data the
submitter read and deliberately did not send.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| skus | [string](#string) | repeated | Listing SKUs, as ReplaceErrorsRequest takes them. Send every variant SKU of each listing you compared. A SKU you leave out still shows its correction as being sent. |
| checked_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | Must be set. When the submitter read the listing it compared. A correction whose rebuild started after this time is not covered by the skipped send. |






<a name="listing_api-RecordProductDataNotSentResponse"></a>

### RecordProductDataNotSentResponse
RecordProductDataNotSentResponse is empty






<a name="listing_api-ReplaceErrorsRequest"></a>

### ReplaceErrorsRequest
ReplaceErrorsRequest provides all the channel-generated errors for a SKU


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |
| submission_type | [string](#string) |  |  |
| errors | [Error](#listing_api-Error) | repeated |  |
| send_id | [string](#string) |  | The send this answer belongs to. A channel&#39;s answer writer sets it so a cleared error can be traced to the send that carried a merchant&#39;s fix. |






<a name="listing_api-ReplaceErrorsResponse"></a>

### ReplaceErrorsResponse
ReplaceErrorsResponse is empty






<a name="listing_api-RequestIngestionRequest"></a>

### RequestIngestionRequest
RequestIngestionRequest is used to request ingestion of a listing into Zentail


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  | An identifier for this listing that will then be used for the Product Group Label |
| product_type_id | [string](#string) |  |  |
| pivot_attributes | [string](#string) | repeated | The attribute IDs or names that this Listing pivots by (aka variation attributes, variant attributes) |
| attributes | [Attribute](#listing_api-Attribute) | repeated | Listing-level Attributes that are not variant-specific |
| variants | [RequestIngestionRequest.Variant](#listing_api-RequestIngestionRequest-Variant) | repeated |  |






<a name="listing_api-RequestIngestionRequest-Variant"></a>

### RequestIngestionRequest.Variant



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |
| price | [google.type.Money](#google-type-Money) |  |  |
| attributes | [Attribute](#listing_api-Attribute) | repeated |  |






<a name="listing_api-RequestIngestionResponse"></a>

### RequestIngestionResponse
RequestIngestionResponse is used to return the response of the RequestIngestion






<a name="listing_api-SetInventorySubmissionDetailsRequest"></a>

### SetInventorySubmissionDetailsRequest
SetInventorySubmissionDetailsRequest is used to create inventory submission
details


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| submission_id | [int64](#int64) |  |  |
| inventory_level_sent | [int64](#int64) |  |  |
| successful | [bool](#bool) |  |  |






<a name="listing_api-SetInventorySubmissionDetailsResponse"></a>

### SetInventorySubmissionDetailsResponse
SetInventorySubmissionDetailsResponse is currently an empty response






<a name="listing_api-SetStorefrontValidValuesRequest"></a>

### SetStorefrontValidValuesRequest
SetStorefrontValidValuesRequest sets the valid values for an attribute spec
whose valid values are unique to each storefront instance.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| account_id | [int64](#int64) |  |  |
| storefront_id | [int64](#int64) |  |  |
| spec_id | [string](#string) |  |  |
| valid_values | [string](#string) | repeated |  |






<a name="listing_api-SetStorefrontValidValuesResponse"></a>

### SetStorefrontValidValuesResponse
SetStorefrontValidValuesResponse is an empty response.






<a name="listing_api-SkuListing"></a>

### SkuListing
SkuListing pairs a SKU with the listing that carries it, so a caller can
group by listing. eBay charges its revision budget per listing rather than
per SKU, and groups variations under one listing (ZEN-4477).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |
| listing_id | [string](#string) |  | Zentail&#39;s listing id, matching Listing.id -- not the channel&#39;s, which this file calls channel_listing_id. Both sit on the variant row, and Zentail&#39;s is the safe one to meter a revision budget against because it groups every variation, so it can only over-group. On account 338 eBay storefront 3 (2026-09-11), 25 of 28 multi-SKU listings shared one channel id and 3 carried one per SKU: grouping by the channel id would split those 3 and emit more, and under-emitting is the safe direction for a cap you must not overrun. |






<a name="listing_api-UpdateChannelListingIDRequest"></a>

### UpdateChannelListingIDRequest
UpdateChannelListingIDRequest provides the status of a SKU


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |
| channel_id | [string](#string) |  |  |






<a name="listing_api-UpdateChannelListingIDResponse"></a>

### UpdateChannelListingIDResponse
UpdateChannelListingIDResponse is empty






<a name="listing_api-UpdateStatusRequest"></a>

### UpdateStatusRequest
UpdateStatusRequest provides the status of a SKU


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |
| status | [StandardStatus](#listing_api-StandardStatus) |  |  |
| channel_status | [string](#string) |  |  |
| channel_id | [string](#string) |  | The channel&#39;s ID for this particular SKU. Should be more specific than Listing. |
| listing_url | [string](#string) |  |  |
| buyable | [bool](#bool) |  |  |
| channel_listing_id | [string](#string) |  | The channel&#39;s listing-level id (Amazon ASIN, eBay ItemID, Walmart id), distinct from channel_id (the variant-level id). |






<a name="listing_api-UpdateStatusResponse"></a>

### UpdateStatusResponse
UpdateStatusResponse is empty






<a name="listing_api-UpdateSubmissionRequest"></a>

### UpdateSubmissionRequest
UpdateSubmissionRequest is used to move a submission to another status


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| sku | [string](#string) |  |  |
| type | [string](#string) |  | the submission type used when creating the submission |
| content_received | [string](#string) |  |  |
| metadata | [UpdateSubmissionRequest.MetadataEntry](#listing_api-UpdateSubmissionRequest-MetadataEntry) | repeated |  |
| changed_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| status | [UpdateSubmissionRequest.Status](#listing_api-UpdateSubmissionRequest-Status) |  |  |
| send_id | [string](#string) |  | send_id names the send this answers: the send_id the writer put on the Submission it created. Listing records the answer only when it matches the held row&#39;s send_id; when either side has none it falls back to its own rules. |






<a name="listing_api-UpdateSubmissionRequest-MetadataEntry"></a>

### UpdateSubmissionRequest.MetadataEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 


<a name="listing_api-Error-Severity"></a>

### Error.Severity


| Name | Number | Description |
| ---- | ------ | ----------- |
| SEVERITY_UNSPECIFIED | 0 |  |
| SEVERITY_NOTICE | 1 |  |
| SEVERITY_WARNING | 2 |  |
| SEVERITY_ERROR | 3 |  |



<a name="listing_api-Error-Type"></a>

### Error.Type


| Name | Number | Description |
| ---- | ------ | ----------- |
| TYPE_UNSPECIFIED | 0 |  |
| TYPE_MISSING_VALUE | 1 |  |
| TYPE_INVALID_VALUE | 2 |  |
| TYPE_RESTRICTED_VALUE | 3 |  |
| TYPE_OTHER | 4 |  |
| TYPE_TOO_MANY_VALUES | 5 | The attribute carries more values than the channel accepts for it. The channel rejects the whole submission over its cap, so Zentail omits this one attribute and reports it here. |



<a name="listing_api-StandardStatus"></a>

### StandardStatus
StandardStatus is the standardized status of a listing as defined by Zentail

| Name | Number | Description |
| ---- | ------ | ----------- |
| STANDARD_STATUS_UNSPECIFIED | 0 |  |
| STANDARD_STATUS_PUBLISHED | 1 |  |
| STANDARD_STATUS_UNPUBLISHED | 2 |  |
| STANDARD_STATUS_SUPPRESSED | 3 |  |
| STANDARD_STATUS_RETIRED | 4 |  |



<a name="listing_api-UpdateSubmissionRequest-Status"></a>

### UpdateSubmissionRequest.Status


| Name | Number | Description |
| ---- | ------ | ----------- |
| STATUS_UNSPECIFIED | 0 |  |
| STATUS_SUBMITTED | 1 |  |
| STATUS_ACCEPTED | 2 |  |
| STATUS_REJECTED | 3 |  |


 

 


<a name="listing_api-ListingService"></a>

### ListingService
ListingService provides a service for listing related operations
This includes, retrieving listings as well as sending back statuses to
Zentail.

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| Get | [GetRequest](#listing_api-GetRequest) | [Listing](#listing_api-Listing) | Get retrieves a single listing by its ID |
| GetBySKU | [GetBySKURequest](#listing_api-GetBySKURequest) | [Listing](#listing_api-Listing) | GetBySKU retrieves a single listing which contains a variant with the given SKU |
| CategoryForSKU | [CategoryForSKURequest](#listing_api-CategoryForSKURequest) | [CategoryForSKUResponse](#listing_api-CategoryForSKUResponse) | CategoryForSKU retusns the category for a given SKU Since the category is only available on the listing level, this will return the category and potentially save a call to GetBySKU if only the variant is needed |
| GetVariant | [GetVariantRequest](#listing_api-GetVariantRequest) | [Variant](#listing_api-Variant) | GetVariant retrieves a single variant by its SKU |
| ListNewListings | [ListSinceRequest](#listing_api-ListSinceRequest) | [ListListingsResponse](#listing_api-ListListingsResponse) | ListNewListings will list any listing created or updated since the given timestamp where:

1. Product data is enabled for at least one Variant in the Listing

2. No variants have a channel ID |
| ListUpdatedListings | [ListSinceRequest](#listing_api-ListSinceRequest) | [ListListingsResponse](#listing_api-ListListingsResponse) | ListUpdateListings will return any listing that:

1. Has at least one Variant with a channel ID

2. Has a Product Data change since the last timestamp (including Variants)

3. Product Data is enabled for the Listing |
| ListVariantsWithUpdatedInventory | [ListInventorySinceRequest](#listing_api-ListInventorySinceRequest) | [ListVariantsResponse](#listing_api-ListVariantsResponse) | ListVariantsWithUpdatedInventory will return any variant that:

1. Has an inventory change since the last timestamp

2. Inventory Data is enabled for the Variant |
| ListSkusWithUpdatedInventory | [ListInventorySinceRequest](#listing_api-ListInventorySinceRequest) | [ListSkusResponse](#listing_api-ListSkusResponse) | ListSkusWithUpdatedInventory returns only the SKUs of variants that:

1. Have an inventory change since the last timestamp

2. Have Inventory Data enabled for the Variant

Unlike ListVariantsWithUpdatedInventory it skips full-variant hydration, returning the matching SKUs directly so a high-frequency poller does not load the listing DB. Consumers re-fetch full variants via GetVariant. |
| ListSkusWithInventoryDrift | [ListInventoryDriftRequest](#listing_api-ListInventoryDriftRequest) | [ListSkusResponse](#listing_api-ListSkusResponse) | ListSkusWithInventoryDrift returns the SKUs of inventory-enabled variants whose last recorded submission to the channel disagrees with the quantity Zentail currently intends to send.

This is a level check, not an edge trigger. ListSkusWithUpdatedInventory reports a variant once, when its inventory timestamp advances, so an event dropped by the poller can never be retried and the row stays stranded (ZEN-4161). Drift is derived from state we already store, so it re-reports the row on every call until a send lands, then goes quiet on its own.

The response is capped server-side and carries no cursor: a level check needs none, because whatever the cap cuts off is reported on the next call, oldest stranded row first. |
| ListVariantsWithUpdatedPricing | [ListSinceRequest](#listing_api-ListSinceRequest) | [ListVariantsResponse](#listing_api-ListVariantsResponse) | ListVariantsWithUpdatedPricing will return any variant that:

1. Has a pricing change since the last timestamp

2. Pricing Data is enabled for the Variant |
| UpdateStatus | [UpdateStatusRequest](#listing_api-UpdateStatusRequest) | [UpdateStatusResponse](#listing_api-UpdateStatusResponse) | UpdateStatus updates the status of a listing |
| UpdateChannelListingID | [UpdateChannelListingIDRequest](#listing_api-UpdateChannelListingIDRequest) | [UpdateChannelListingIDResponse](#listing_api-UpdateChannelListingIDResponse) | UpdateChannelListingID updates the channel ID for the listing |
| ReplaceErrors | [ReplaceErrorsRequest](#listing_api-ReplaceErrorsRequest) | [ReplaceErrorsResponse](#listing_api-ReplaceErrorsResponse) | ReplaceErrors replaces the errors for a variant |
| RecordProductDataNotSent | [RecordProductDataNotSentRequest](#listing_api-RecordProductDataNotSentRequest) | [RecordProductDataNotSentResponse](#listing_api-RecordProductDataNotSentResponse) | RecordProductDataNotSent tells listing that a channel&#39;s product-data submitter read these listings and deliberately sent nothing, for example because the channel already holds the same payload. Listing then stops showing a merchant&#39;s pending correction to these SKUs&#39; errors as being sent to the channel. This covers only corrections whose rebuild started at or before checked_at. It is advisory: a failure never blocks the submitter. |
| CreateSubmissions | [CreateSubmissionsRequest](#listing_api-CreateSubmissionsRequest) | [CreateSubmissionsResponse](#listing_api-CreateSubmissionsResponse) | CreateSubmissions replaces the submissions for a variant This can be used at any stage, but is most recommended for the intitial creation of a new submission. For updating submissions after creation see UpdateSubmission |
| UpdateSubmission | [UpdateSubmissionRequest](#listing_api-UpdateSubmissionRequest) | [Submission](#listing_api-Submission) | UpdateSubmission is used to move a submission to another status this can be done when its actually submitted for ingestion and/or when the ingestion is complete. |
| SetInventorySubmissionDetails | [SetInventorySubmissionDetailsRequest](#listing_api-SetInventorySubmissionDetailsRequest) | [SetInventorySubmissionDetailsResponse](#listing_api-SetInventorySubmissionDetailsResponse) | SetInventorySubmissionDetails is used to set the inventory details for a given submission |
| BeginIngestion | [BeginIngestionRequest](#listing_api-BeginIngestionRequest) | [BeginIngestionResponse](#listing_api-BeginIngestionResponse) | BeginIngestion is used to initiate the ingestion of listings for a given storefront. Needs to be called before RequestIngestion. |
| RequestIngestion | [RequestIngestionRequest](#listing_api-RequestIngestionRequest) | [RequestIngestionResponse](#listing_api-RequestIngestionResponse) | RequestIngestion is used to request ingestion of a listing into Zentail. Need to call BeginIngestion before calling this method. |
| EndIngestion | [EndIngestionRequest](#listing_api-EndIngestionRequest) | [EndIngestionResponse](#listing_api-EndIngestionResponse) | EndIngestion is used to end the ingestion of Listings Needs to be called after all Listings requiring ingestion have been requested so that the generated Ingestion Plan can be applied. |
| SetStorefrontValidValues | [SetStorefrontValidValuesRequest](#listing_api-SetStorefrontValidValuesRequest) | [SetStorefrontValidValuesResponse](#listing_api-SetStorefrontValidValuesResponse) | SetStorefrontValidValues sets the valid values for an attribute spec whose valid values are unique to each storefront instance (e.g. a channel&#39;s approved item types, or a seller&#39;s business policies). |
| GetStorefrontValidValues | [GetStorefrontValidValuesRequest](#listing_api-GetStorefrontValidValuesRequest) | [GetStorefrontValidValuesResponse](#listing_api-GetStorefrontValidValuesResponse) | GetStorefrontValidValues reads back the values SetStorefrontValidValues stored, so a storefront-scoped picker can offer them. |

 



<a name="api_listing_settings-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/listing/settings.proto



<a name="listing_api-Settings"></a>

### Settings
Settings represent Listing Settings at any level (Variant, Integration, etc).


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| id | [string](#string) |  |  |
| string_value | [string](#string) |  |  |
| bool_value | [bool](#bool) |  |  |





 

 

 

 



<a name="api_listing_submission-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/listing/submission.proto



<a name="listing_api-Submission"></a>

### Submission
Submission represents specific data sent to a channel for a particular SKU


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| submission_id | [int64](#int64) |  | submission_id is returned by the API, setting this when calling ReplaceSubmissions will have no effect |
| sku | [string](#string) |  |  |
| content_sent | [string](#string) |  |  |
| content_received | [string](#string) |  |  |
| metadata | [Submission.MetadataEntry](#listing_api-Submission-MetadataEntry) | repeated |  |
| type | [string](#string) |  | type is a user-specified type which is used to match like submissions when doing a replace operation |
| successful | [bool](#bool) |  |  |
| submitted_attribute_version_ids | [string](#string) | repeated | submitted_attribute_version_ids are the Attribute Version IDs of all of the Attributes that were part of this Submission. This is used to show the user in Zentail when each of the Attributes in the Listing were submitted. This is also reflected in the Listing and Variant endpoints via the submitted_at timestamp on each Attribute |
| prepared_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| submitted_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| acknowledged_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| send_id | [string](#string) |  | send_id names the send this row records. The writer picks it, and repeats it on every UpdateSubmission that answers this send. |






<a name="listing_api-Submission-MetadataEntry"></a>

### Submission.MetadataEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [string](#string) |  |  |





 

 

 

 



<a name="api_listing_taxonomy-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/listing/taxonomy.proto



<a name="listing_api-AttributeSpec"></a>

### AttributeSpec
AttributeSpec is the specification of an attribute within a Product Type on
your channel.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attribute_spec_id | [string](#string) |  | This is the ID that will be used when retrieving listing data or submitting error to Zentail. It should reflect whatever meaningful identifier can be used to ingest this attribute into your system. In the past we have seen it be a numeric identifier or an xpath/jsonpath string |
| display_name | [string](#string) |  | Human-readable name for the attribute. Used for display purposes only. |
| type | [AttributeSpec.Type](#listing_api-AttributeSpec-Type) |  |  |
| valid_values | [string](#string) | repeated | If the type is SELECT or MULTI_SELECT, provide the valid values here |
| valid_units | [string](#string) | repeated | If the type is NUMERIC_WITH_UNITS, provide the valid units here |
| object_spec | [AttributeSpec.ObjectSpecEntry](#listing_api-AttributeSpec-ObjectSpecEntry) | repeated | The object_spec is used to specify the structure of an object. This is only used when the type is TYPE_MULTI_OBJECT. |
| object_field_specs | [AttributeSpec.ObjectFieldSpecsEntry](#listing_api-AttributeSpec-ObjectFieldSpecsEntry) | repeated | The object_field_specs describes each sub-attribute of a TYPE_MULTI_OBJECT attribute, including per-sub-field valid values for enum sub-fields. |
| unit | [string](#string) |  | Optional, used to specify the unit of the numeric value when the type is TYPE_NUMERIC This will allow Zentail to convert values with units in Zentail to a single numeric value if your channel does not support units |
| level | [AttributeSpec.Level](#listing_api-AttributeSpec-Level) |  |  |
| classification | [AttributeSpec.Classification](#listing_api-AttributeSpec-Classification) |  |  |
| usage | [AttributeSpec.Usage](#listing_api-AttributeSpec-Usage) |  |  |
| description | [string](#string) |  | Description is a human-readable description of the attribute |
| examples | [string](#string) | repeated | Examples is a string containing examples of valid values for the attribute these are just for human consumption and are strings not neccessarily valid attribute values |
| max_unique_items | [int64](#int64) |  | max unique items indicates the largest number of unique items that can be set for this attribute. |
| suggested_values | [string](#string) | repeated | suggested values is an array of values provided as an optional enumeration of specific values that are recommended for this attribute. |
| max_value_characters | [int64](#int64) | optional | Longest value the channel accepts, in characters. 0 means no limit. Unset means the caller did not send it. |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| created_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |






<a name="listing_api-AttributeSpec-ObjectFieldSpec"></a>

### AttributeSpec.ObjectFieldSpec
ObjectFieldSpec carries the type and, for enum sub-fields, the valid
values of a single sub-attribute within a TYPE_MULTI_OBJECT attribute.
object_spec cannot carry per-sub-field valid values (it maps to Type
only), so object_field_specs supersedes it for multi-object enums.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| type | [AttributeSpec.Type](#listing_api-AttributeSpec-Type) |  |  |
| valid_values | [string](#string) | repeated |  |






<a name="listing_api-AttributeSpec-ObjectFieldSpecsEntry"></a>

### AttributeSpec.ObjectFieldSpecsEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [AttributeSpec.ObjectFieldSpec](#listing_api-AttributeSpec-ObjectFieldSpec) |  |  |






<a name="listing_api-AttributeSpec-ObjectSpecEntry"></a>

### AttributeSpec.ObjectSpecEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [AttributeSpec.Type](#listing_api-AttributeSpec-Type) |  |  |






<a name="listing_api-ProductType"></a>

### ProductType
ProductType are detailed classifications dictated by the channel.
They should be at least as specific as the Category.
Generally they should be more specific than the Category.
Product Types are used to specify which attributes are required and
recommended for a given Listing.
If this is not a concept in your system, you should create a product type for
each category.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type_id | [string](#string) |  |  |
| display_name | [string](#string) |  |  |
| updated_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |
| created_at | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  |  |





 


<a name="listing_api-AttributeSpec-Classification"></a>

### AttributeSpec.Classification
Classification specifies whether this AttributeSpec relates to
Product, Inventory, or Pricing data

| Name | Number | Description |
| ---- | ------ | ----------- |
| CLASSIFICATION_UNSPECIFIED | 0 |  |
| CLASSIFICATION_PRODUCT | 1 |  |
| CLASSIFICATION_INVENTORY | 2 |  |
| CLASSIFICATION_PRICING | 3 |  |
| CLASSIFICATION_LOGISTICS | 4 |  |
| CLASSIFICATION_IDENTIFIER | 5 |  |



<a name="listing_api-AttributeSpec-Level"></a>

### AttributeSpec.Level
Level specifies whether this AttributeSpec should be rendered
on the Listing-level or the Variant-level

| Name | Number | Description |
| ---- | ------ | ----------- |
| LEVEL_UNSPECIFIED | 0 |  |
| LEVEL_LISTING | 1 |  |
| LEVEL_VARIANT | 2 |  |



<a name="listing_api-AttributeSpec-Type"></a>

### AttributeSpec.Type
Type specifies what form the related attribute should be rendered into

| Name | Number | Description |
| ---- | ------ | ----------- |
| TYPE_UNSPECIFIED | 0 |  |
| TYPE_TEXT | 1 |  |
| TYPE_SELECT | 2 |  |
| TYPE_NUMERIC | 3 |  |
| TYPE_NUMERIC_WITH_UNITS | 4 |  |
| TYPE_MULTI_TEXT | 5 |  |
| TYPE_MULTI_SELECT | 6 |  |
| TYPE_MONEY | 7 |  |
| TYPE_MULTI_OBJECT | 8 |  |



<a name="listing_api-AttributeSpec-Usage"></a>

### AttributeSpec.Usage
Usage indicates if the spec is required or just recommended

| Name | Number | Description |
| ---- | ------ | ----------- |
| USAGE_UNSPECIFIED | 0 |  |
| USAGE_AVAILABLE | 1 |  |
| USAGE_REQUIRED | 2 |  |
| USAGE_RECOMMENDED | 3 |  |


 

 

 



<a name="api_listing_taxonomy_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/listing/taxonomy_service.proto



<a name="listing_api-AttributeSpecRequest"></a>

### AttributeSpecRequest
AttributeSpecRequest is used to retrieve a single Attribute Spec


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type_id | [string](#string) |  |  |
| attribute_spec_id | [string](#string) |  |  |






<a name="listing_api-CreateAttributeSpecRequest"></a>

### CreateAttributeSpecRequest
CreateAttributeSpecRequest is used to create a new AttributeSpec


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type_id | [string](#string) |  |  |
| attribute_spec | [AttributeSpec](#listing_api-AttributeSpec) |  |  |






<a name="listing_api-CreateProductTypeRequest"></a>

### CreateProductTypeRequest
CreateProductTypeRequest is used to create a new ProductType


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type | [ProductType](#listing_api-ProductType) |  |  |






<a name="listing_api-CreateProductTypeResponse"></a>

### CreateProductTypeResponse
CreateProductTypeResponse returns the newly created ProductType


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type | [ProductType](#listing_api-ProductType) |  |  |






<a name="listing_api-DeleteAttributeSpecRequest"></a>

### DeleteAttributeSpecRequest
DeleteAttributeSpecRequest is used to Delete an AttributeSpec


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type_id | [string](#string) |  |  |
| attribute_spec_id | [string](#string) |  |  |






<a name="listing_api-DeleteAttributeSpecResponse"></a>

### DeleteAttributeSpecResponse
DeleteAttributeSpecResponse is returned after deleting an AttributeSpec






<a name="listing_api-DeleteProductTypeRequest"></a>

### DeleteProductTypeRequest
DeleteProductTypeRequest is used to delete an existing ProductType


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type_id | [string](#string) |  |  |






<a name="listing_api-DeleteProductTypeResponse"></a>

### DeleteProductTypeResponse
DeleteProductTypeResponse is returned by the DeleteProduct type action






<a name="listing_api-ListAttributeSpecsRequest"></a>

### ListAttributeSpecsRequest
ListAttributeSpecsRequest is used to list all AttributeSpecs for a given product_type_id


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type_id | [string](#string) |  |  |






<a name="listing_api-ListAttributeSpecsResponse"></a>

### ListAttributeSpecsResponse
ListAttributeSpecsResponse contains all of the AttributeSpecs returned


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attribute_specs | [AttributeSpec](#listing_api-AttributeSpec) | repeated |  |






<a name="listing_api-ListProductTypesRequest"></a>

### ListProductTypesRequest
ListProductTypesRequest is used to send the ListProductTypes request






<a name="listing_api-ListProductTypesResponse"></a>

### ListProductTypesResponse
ListProductTypesResponse contains all of the product types returned


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_types | [ProductType](#listing_api-ProductType) | repeated |  |






<a name="listing_api-UpdateAttributeSpecRequest"></a>

### UpdateAttributeSpecRequest
UpdateAttributeSpecRequest is used to update an existing AttributeSpec


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| product_type_id | [string](#string) |  |  |
| attribute_spec | [AttributeSpec](#listing_api-AttributeSpec) |  |  |





 

 

 


<a name="listing_api-TaxonomyService"></a>

### TaxonomyService
TaxonomyService provides a service for managing the Taxonomy data
for a Listing integration.

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| ListProductTypes | [ListProductTypesRequest](#listing_api-ListProductTypesRequest) | [ListProductTypesResponse](#listing_api-ListProductTypesResponse) | ListProductTypes will return all product types |
| CreateProductType | [CreateProductTypeRequest](#listing_api-CreateProductTypeRequest) | [CreateProductTypeResponse](#listing_api-CreateProductTypeResponse) | CreateProductType will create a new ProductType |
| DeleteProductType | [DeleteProductTypeRequest](#listing_api-DeleteProductTypeRequest) | [DeleteProductTypeResponse](#listing_api-DeleteProductTypeResponse) | DeleteProductType will delete the ProductType with the given ID |
| AttributeSpec | [AttributeSpecRequest](#listing_api-AttributeSpecRequest) | [AttributeSpec](#listing_api-AttributeSpec) | AttributeSpec can be used to retrieve a single AttributeSpec |
| ListAttributeSpecs | [ListAttributeSpecsRequest](#listing_api-ListAttributeSpecsRequest) | [ListAttributeSpecsResponse](#listing_api-ListAttributeSpecsResponse) | ListAttributeSpecs will return all AttributeSpecs for the given product_type_id |
| CreateAttributeSpec | [CreateAttributeSpecRequest](#listing_api-CreateAttributeSpecRequest) | [AttributeSpec](#listing_api-AttributeSpec) | CreateAttributeSpec will create a new AttributeSpec |
| UpdateAttributeSpec | [UpdateAttributeSpecRequest](#listing_api-UpdateAttributeSpecRequest) | [AttributeSpec](#listing_api-AttributeSpec) | UpdateAttributeSpec will update the AttributeSpec with the given product_type_id and attribute_spec_id |
| DeleteAttributeSpec | [DeleteAttributeSpecRequest](#listing_api-DeleteAttributeSpecRequest) | [DeleteAttributeSpecResponse](#listing_api-DeleteAttributeSpecResponse) | DeleteAttributeSpec will delete the AttributeSpec with the given product_type_id and attribute_spec_id |

 



<a name="api_orders_orders_service-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## api/orders/orders_service.proto



<a name="orders_api-CancelItemsRequest"></a>

### CancelItemsRequest
CancelItemsRequest is the request to cancel items in an order.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| channel_order_id | [string](#string) |  | The order ID used by your channel when creating the order |
| cancel_quantities | [CancelItemsRequest.CancelQuantitiesEntry](#orders_api-CancelItemsRequest-CancelQuantitiesEntry) | repeated | A map of line item IDs to quantities to cancel |






<a name="orders_api-CancelItemsRequest-CancelQuantitiesEntry"></a>

### CancelItemsRequest.CancelQuantitiesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="orders_api-CancelItemsResponse"></a>

### CancelItemsResponse
CancelItemsResponse is the response to a CancelItems request.






<a name="orders_api-CancelledOrder"></a>

### CancelledOrder
CancelledOrder is a lean view of an order cancelled in whole or in part,
carrying the fields a cancel poller needs.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| channel_order_id | [string](#string) |  | The order ID used by the channel when the order was created. |
| order_number | [int64](#int64) |  | The internal Zentail order number. |
| status | [string](#string) |  | Internal Zentail order status. A partly cancelled order usually keeps the status of its remaining lines, such as SHIPPED, so use the lines to find what was cancelled. |
| sales_channel_status | [string](#string) |  | The sales-channel status (reseller_status column). |
| order_ts | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | When the order was placed. |
| last_updated_ts | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | When the order was last updated. |
| cancellation_reason | [string](#string) |  | The reason recorded with the order&#39;s most recent cancel, if any. There is one per order, so each cancel replaces the last one&#39;s reason, and it may come from the channel rather than the merchant. |
| line_items | [CancelledOrderLineItem](#orders_api-CancelledOrderLineItem) | repeated | Every line on the order, cancelled or not. |






<a name="orders_api-CancelledOrderLineItem"></a>

### CancelledOrderLineItem
CancelledOrderLineItem is one line of a CancelledOrder, with how much of it
was cancelled.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| line_item_id | [string](#string) |  | The Zentail line item id (purchase_order_product id), as a string to match ShippedOrderLineItem.line_item_id. |
| channel_line_item_id | [string](#string) |  | The channel&#39;s own line item id, when the channel assigns one. |
| sku | [string](#string) |  | The SKU for this line. |
| channel_sku | [string](#string) |  | The SKU the channel itself listed this line under; see ShippedOrderLineItem.channel_sku. |
| quantity | [int64](#int64) |  | The ordered quantity for this line. |
| cancelled_quantity | [int64](#int64) |  | How many units of this line are cancelled. For a line whose status is CANCELLED this is every unit not returned, even when the cancel set only the line status. |
| status | [string](#string) |  | Internal Zentail line status, such as PENDING, SHIPPED, CANCELLED or PARTIALLY_CANCELLED. |






<a name="orders_api-GetOrderRequest"></a>

### GetOrderRequest
GetOrderRequest identifies a single order to fetch for the storefront
resolved from the API token. Exactly one identifier must be set.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| channel_order_id | [string](#string) |  | The order ID used by the channel when the order was created (reseller_order_id), scoped to the token&#39;s integration. |
| order_number | [int64](#int64) |  | The internal Zentail order number (order_number). |
| purchase_order_id | [int64](#int64) |  | The internal Zentail order id (purchase_order_id). |






<a name="orders_api-GetOrderResponse"></a>

### GetOrderResponse
GetOrderResponse carries the requested order in the lean ShippedOrder view.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| order | [ShippedOrder](#orders_api-ShippedOrder) |  |  |






<a name="orders_api-ListCancelledOrdersRequest"></a>

### ListCancelledOrdersRequest
ListCancelledOrdersRequest is the request to list cancelled /
partially-cancelled orders for the storefront resolved from the API token.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| last_updated_ts | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | Only return orders whose last update is at or after this time (inclusive). An order&#39;s last update time is stamped when the change starts, not when it commits, so start each poll a little before the previous poll began. |
| cursor | [string](#string) |  | Opaque pagination cursor. Empty for the first page; otherwise the next_page_cursor returned by the previous response. |
| page_size | [int32](#int32) |  | Maximum number of orders to return. Zero or negative uses the server default; the server may clamp to a maximum. |






<a name="orders_api-ListCancelledOrdersResponse"></a>

### ListCancelledOrdersResponse
ListCancelledOrdersResponse is a single page of cancelled orders.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| orders | [CancelledOrder](#orders_api-CancelledOrder) | repeated |  |
| next_page_cursor | [string](#string) |  | The cursor token for the next page of results. If empty, there are no more results. |






<a name="orders_api-ListShippedOrdersRequest"></a>

### ListShippedOrdersRequest
ListShippedOrdersRequest is the request to list shipped /
partially-shipped orders for the storefront resolved from the API token.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| last_updated_ts | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | Only return orders whose last update is at or after this time (inclusive). Maps to the channel-order last update timestamp; named to match the existing salesOrder list wording (lastUpdatedTs). |
| sales_channel_status | [string](#string) |  | Optional additional filter on the sales-channel status (the reseller_status column), e.g. the channel&#39;s own shipped status. The internal SHIPPED / PARTIALLY_SHIPPED filter is always applied regardless of this value. |
| cursor | [string](#string) |  | Opaque pagination cursor. Empty for the first page; otherwise the next_page_cursor returned by the previous response. |
| page_size | [int32](#int32) |  | Maximum number of orders to return. Zero or negative uses the server default; the server may clamp to a maximum. |
| include_channel_fulfilled_orders | [bool](#bool) |  | Include channel-fulfilled (FBA / AFN) orders. Defaults to false: such orders are excluded because the seller does not confirm shipment for them. Set true to include them anyway. |






<a name="orders_api-ListShippedOrdersResponse"></a>

### ListShippedOrdersResponse
ListShippedOrdersResponse is a single page of shipped orders.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| orders | [ShippedOrder](#orders_api-ShippedOrder) | repeated |  |
| next_page_cursor | [string](#string) |  | The cursor token for the next page of results. If empty, there are no more results. |






<a name="orders_api-ShippedOrder"></a>

### ShippedOrder
ShippedOrder is a lean view of a shipped / partially-shipped order,
carrying only the fields a shipment-confirmation poller needs.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| channel_order_id | [string](#string) |  | The order ID used by the channel when the order was created. |
| status | [string](#string) |  | Internal Zentail order status: SHIPPED or PARTIALLY_SHIPPED. |
| sales_channel_status | [string](#string) |  | The sales-channel status (reseller_status column). |
| last_updated_ts | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | When the order was last updated. |
| order_number | [int64](#int64) |  | The internal Zentail order number. |
| marketplace_id | [string](#string) |  | The sales channel&#39;s marketplace id (e.g. the Amazon marketplace). |
| standard_service_level | [string](#string) |  | The standardized requested service level, used as a carrier-mapping fallback when a package carries no service level of its own. |
| line_items | [ShippedOrderLineItem](#orders_api-ShippedOrderLineItem) | repeated | Order-level line items, carrying the channel line-item id and ordered quantity needed to map shipped packages back to channel order items. |
| packages | [ShippedOrderPackage](#orders_api-ShippedOrderPackage) | repeated | Shipped packages (one per tracking number) with their per-line shipped quantities — the unit of shipment confirmation. |






<a name="orders_api-ShippedOrderLineItem"></a>

### ShippedOrderLineItem
ShippedOrderLineItem is an order-level line item (not package-scoped),
carrying the identifiers needed to resolve a shipped package line back to
the channel&#39;s order item.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| line_item_id | [string](#string) |  | The Zentail line item id (purchase_order_product id), as a string to match the channel-facing representation. |
| channel_line_item_id | [string](#string) |  | The channel&#39;s own line item id, when the channel assigns one. |
| sku | [string](#string) |  | The SKU for this line. |
| quantity | [int64](#int64) |  | The ordered quantity for this line. |
| channel_sku | [string](#string) |  | The SKU the channel itself listed this line under (reseller_suggested_sku). Differs from sku whenever the line is an alias of a catalog product, so channel-side lookups keyed on the seller SKU must use this rather than sku. |






<a name="orders_api-ShippedOrderPackage"></a>

### ShippedOrderPackage
ShippedOrderPackage is a single shipped package (one tracking number) with
the line quantities it shipped.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| package_id | [int64](#int64) |  | The Zentail package id. |
| carrier | [string](#string) |  | Shipping carrier. |
| service_level | [string](#string) |  | Carrier service level. |
| tracking | [string](#string) |  | Tracking number. |
| shipped_ts | [google.protobuf.Timestamp](#google-protobuf-Timestamp) |  | When the package shipped. |
| items | [ShippedOrderPackageItem](#orders_api-ShippedOrderPackageItem) | repeated | The line items (and shipped quantities) in this package. |






<a name="orders_api-ShippedOrderPackageItem"></a>

### ShippedOrderPackageItem
ShippedOrderPackageItem is one line&#39;s shipped quantity within a package.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| line_item_id | [string](#string) |  | The Zentail line item id (purchase_order_product id); matches ShippedOrderLineItem.line_item_id. |
| sku | [string](#string) |  | The SKU for this line. |
| quantity | [int64](#int64) |  | The quantity of this line shipped in this package. |
| channel_sku | [string](#string) |  | The SKU the channel itself listed this line under; see ShippedOrderLineItem.channel_sku. |





 

 

 


<a name="orders_api-OrdersService"></a>

### OrdersService
OrdersService provides a service for managing sales order data
for a Listing integration.

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| CancelItems | [CancelItemsRequest](#orders_api-CancelItemsRequest) | [CancelItemsResponse](#orders_api-CancelItemsResponse) | CancelItems cancels items in an order. |
| ListShippedOrders | [ListShippedOrdersRequest](#orders_api-ListShippedOrdersRequest) | [ListShippedOrdersResponse](#orders_api-ListShippedOrdersResponse) | ListShippedOrders returns orders whose internal Zentail status is SHIPPED or PARTIALLY_SHIPPED, for shipment-confirmation polling.

The internal status filter is enforced server-side; callers cannot request other statuses. Channel-fulfilled orders (FBA / AFN) are excluded by default, since the seller does not confirm shipment for them; set include_channel_fulfilled_orders to include them. Results are keyset-paginated: pass the next_page_cursor from the previous response to fetch the next page. An empty next_page_cursor means there are no more results. The storefront / integration is resolved from the API token, not the request. |
| ListCancelledOrders | [ListCancelledOrdersRequest](#orders_api-ListCancelledOrdersRequest) | [ListCancelledOrdersResponse](#orders_api-ListCancelledOrdersResponse) | ListCancelledOrders returns orders cancelled in whole or in part, for cancel polling: orders with at least one cancelled line, or whose internal Zentail status is CANCELLED or PARTIALLY_CANCELLED.

Find what was cancelled from the lines, not the order status: a partly cancelled order usually keeps the status of its remaining lines. Each line&#39;s cancelled_quantity is the number of its units cancelled. An order with no lines can still come back, with status CANCELLED; key it by order_number.

It returns every cancel recorded in Zentail, including ones the channel reported, not only the merchant&#39;s. Each order carries all of its lines, cancelled or not. Results are the orders&#39; current state, not cancel events: an order comes back each time it is updated, and a line&#39;s cancelled_quantity can rise again later, or fall if a cancel is undone. So a caller must keep, for each line, the cancelled_quantity it last acted on, act only when the count rises above it, and lower it when the count falls.

The cancel filter is enforced server-side; callers cannot request other orders. Results are keyset-paginated in last-update order: pass the next_page_cursor from the previous response to fetch the next page. An empty next_page_cursor means there are no more results. The storefront / integration is resolved from the API token, not the request. |
| GetOrder | [GetOrderRequest](#orders_api-GetOrderRequest) | [GetOrderResponse](#orders_api-GetOrderResponse) | GetOrder returns a single order by one of its identifiers, in the same lean ShippedOrder view ListShippedOrders returns. Unlike ListShippedOrders it applies no status filter, returning the order whatever its status, so a caller (e.g. the shipment-confirmation CLI) can fetch a specific order by channel order id, Zentail order number, or Zentail order id. The storefront / integration is resolved from the API token; a channel_order_id lookup is scoped to that integration. Returns NOT_FOUND when no order matches. |

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

