

# ClmDeleteIssuer

clmDeleteIssuer deletes a PKI certificate issuer. It is a clm-only copy of the legacy delete-item command (L-11) that refuses an item that is not a PKI certificate issuer.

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
|**cascade** | **Boolean** | Also delete the issuers linked below this issuer (their child issuers, recursively) |  [optional] |



