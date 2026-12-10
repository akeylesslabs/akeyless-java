

# DynamicSecretUpdateArtifactory

dynamicSecretUpdateArtifactory is a command that updates artifactory dynamic secret

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**araEnabled** | **Boolean** | Deprecated, use update-item. Enable or disable Agentic Runtime Authority rule enforcement for this item. |  [optional] |
|**artifactoryAdminName** | **String** | Artifactory Admin Name |  [optional] |
|**artifactoryAdminPwd** | **String** | Artifactory Admin password |  [optional] |
|**artifactoryTokenAudience** | **String** | Token Audience |  |
|**artifactoryTokenScope** | **String** | Token Scope |  |
|**baseUrl** | **String** | Base URL |  [optional] |
|**customUsernameTemplate** | **String** | Customize how temporary usernames are generated using go template |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**description** | **String** | Description of the object |  [optional] |
|**enableAgenticRuntimeAuthority** | **Boolean** | Deprecated, use update-item. Turns Agentic Runtime Authority on or off for this item. |  [optional] |
|**enableAiQuorum** | **Boolean** | Deprecated, use update-item. Turns on AI Quorum checks for this item. |  [optional] |
|**inputRule** | **List&lt;String&gt;** | Deprecated, use update-item. Agentic input rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Sanitize input) |  [optional] |
|**itemCustomFields** | **Map&lt;String, String&gt;** | Additional custom fields to associate with the item |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**name** | **String** | Dynamic secret name |  |
|**newName** | **String** | Dynamic secret name |  [optional] |
|**outputRule** | **List&lt;String&gt;** | Deprecated, use update-item. Agentic output rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Mask secrets) |  [optional] |
|**producerEncryptionKeyName** | **String** | Dynamic producer encryption key |  [optional] |
|**skipDryRun** | **Boolean** | If set, dry-run will be skipped [true/false] |  [optional] |
|**tags** | **List&lt;String&gt;** | Add tags attached to this object |  [optional] |
|**targetName** | **String** | Target name |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**userTtl** | **String** | User TTL |  [optional] |



