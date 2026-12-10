

# GatewayRevokeTmpUsers

gatewayRevokeTmpUsers is a command that revoke producer tmp user [Deprecated: Use dynamic-secret-tmp-creds-delete command]

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**araEnabled** | **Boolean** | Deprecated, use update-item. Enable or disable Agentic Runtime Authority rule enforcement for this item. |  [optional] |
|**enableAgenticRuntimeAuthority** | **Boolean** | Deprecated, use update-item. Turns Agentic Runtime Authority on or off for this item. |  [optional] |
|**enableAiQuorum** | **Boolean** | Deprecated, use update-item. Turns on AI Quorum checks for this item. |  [optional] |
|**host** | **String** | Host |  [optional] |
|**inputRule** | **List&lt;String&gt;** | Deprecated, use update-item. Agentic input rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Sanitize input) |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**name** | **String** | Dynamic secret name |  |
|**outputRule** | **List&lt;String&gt;** | Deprecated, use update-item. Agentic output rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Mask secrets) |  [optional] |
|**revokeAll** | **Boolean** | Revoke All Temp Creds |  [optional] |
|**skipDryRun** | **Boolean** | If set, dry-run will be skipped [true/false] |  [optional] |
|**softDelete** | **Boolean** | Soft Delete |  [optional] |
|**tmpCredsId** | **String** | Tmp Creds ID |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



