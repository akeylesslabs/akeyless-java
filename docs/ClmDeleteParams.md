

# ClmDeleteParams

ClmDeleteParams is the exported alias of clmDeleteParams, for embedding (the flag parser cannot fill an embedded unexported type).

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessibility** | **String** | for personal password manager |  [optional] |
|**deleteImmediately** | **Boolean** | When delete-in-days&#x3D;-1, must be set |  [optional] |
|**deleteInDays** | **Long** | The number of days to wait before deleting the item (relevant for keys only) |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**name** | **String** | Item name |  |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**version** | **Integer** | The specific version you want to delete - 0&#x3D;last version, -1&#x3D;entire item with all versions (default) |  [optional] |



