

# BastionGlobalConf


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**allowedAccessIds** | **List&lt;String&gt;** | Access IDs allowed to open a Remote Access session. An empty list allows every caller that passes RBAC |  [optional] |
|**allowedBastionUrls** | **List&lt;String&gt;** |  |  [optional] |
|**allowedSshUrl** | **String** |  |  [optional] |
|**blockedAccessIds** | **List&lt;String&gt;** | Access IDs refused a Remote Access session, even when allowed |  [optional] |
|**defaultSessionTtlMinutes** | **Long** |  |  [optional] |
|**legacySigningAlg** | **Boolean** |  |  [optional] |
|**rdpUsernameSubClaim** | **String** |  |  [optional] |
|**sshUsernameSubClaim** | **String** |  |  [optional] |



