

# ListItemsOutput


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hasNext** | **Boolean** |  |  [optional] |
|**items** | [**List&lt;Item&gt;**](Item.md) |  |  [optional] |
|**keyDetailsIncluded** | **Boolean** | KeyDetailsIncluded is set when WithKeyDetails was asked for and served; a server without the option leaves it false. |  [optional] |
|**keyDetailsPartial** | **Boolean** | KeyDetailsPartial is set when the key details of some keys of this page could not be read: those keys are listed without them. |  [optional] |
|**nextPage** | **String** |  |  [optional] |
|**protectionKeyNamesPartial** | **Boolean** | ProtectionKeyNamesPartial is set when WithProtectionKeyName was asked for and the protection keys of some secrets of this page could not be read: those secrets are listed without the name. |  [optional] |



