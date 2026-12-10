

# ListItems


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessibility** | **String** | for personal password manager |  [optional] |
|**advancedFilter** | **String** | Filter by item name/username/website or part of it |  [optional] |
|**aiConnectorOnly** | **Boolean** | Filter by items that are AI connectors. Folders under the path are still listed. An older gateway or SaaS ignores it and returns the unfiltered list, which --minimal-view cannot reveal because it omits the marker. |  [optional] |
|**araOnly** | **Boolean** | Filter by AI connectors that an ARA rule lets the caller use |  [optional] |
|**autoPagination** | **String** | Retrieve all items using pagination, when disabled retrieving only first 1000 items |  [optional] |
|**currentFolder** | **Boolean** | List only items in the current folder (excludes subfolders) |  [optional] |
|**filter** | **String** | Filter by item name or part of it |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**minimalView** | **Boolean** | Show only basic information of the items |  [optional] |
|**modifiedAfter** | **Long** | List only secrets modified after specified date (in unix time) |  [optional] |
|**paginationToken** | **String** | Next page reference |  [optional] |
|**path** | **String** | Path to folder |  [optional] |
|**sraOnly** | **Boolean** | Filter by items with SRA functionality enabled |  [optional] |
|**subTypes** | **List&lt;String&gt;** | The item sub types to filter by: generic, password, file, a dynamic secret type (e.g. aws, mysql) or a rotated secret target type. Items match when any value matches. A rotated secret on a linked target matches linked, not its parent target type. |  [optional] |
|**tag** | **String** | Filter by item tag |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**type** | **List&lt;String&gt;** | The item types list of the requested items. In case it is empty, all types of items will be returned. options: [key, static-secret, dynamic-secret, classic-key] |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



