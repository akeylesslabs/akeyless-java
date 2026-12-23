

# ClmListIssuer

clmListIssuer lists the PKI certificate issuers. It is the item-type listing path of the legacy list-items command with the type forced to pki-cert-issuer.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessibility** | **String** | for personal password manager |  [optional] |
|**advancedFilter** | **String** | Filter by item name/username/website or part of it |  [optional] |
|**autoPagination** | **String** | Retrieve all items using pagination, when disabled retrieving only first 1000 items |  [optional] |
|**currentFolder** | **Boolean** | List only items in the current folder (excludes subfolders) |  [optional] |
|**filter** | **String** | Filter by item name or part of it |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**minimalView** | **Boolean** | Show only basic information of the items |  [optional] |
|**modifiedAfter** | **Long** | List only items modified after specified date (in unix time) |  [optional] |
|**paginationToken** | **String** | Next page reference |  [optional] |
|**path** | **String** | Path to folder |  [optional] |
|**tag** | **String** | Filter by item tag |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**filterCaLevel** | **String** | Keep only the issuers of this ca-level: root, intermediate, external or all |  [optional] |



