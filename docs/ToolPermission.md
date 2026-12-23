

# ToolPermission


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**catalogRevision** | **Long** | CatalogRevision is the gateway catalog revision the tool was last set at. A sub-command added to the catalog after it is new and blocked. |  [optional] |
|**name** | **String** |  |  [optional] |
|**state** | **String** | ToolPermissionState is the state an admin gives an AI Connector tool or sub-command. It is a string so that a later state stays additive. |  [optional] |
|**subTools** | [**List&lt;SubToolPermission&gt;**](SubToolPermission.md) |  |  [optional] |



