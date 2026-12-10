

# UpdateAzureTarget

updateAzureTarget is a command that updates an existing target. [Deprecated: Use target-update-azure command]

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**azureCloud** | **String** | Azure cloud environment to use. Values: AzureCloud (default), AzureUSGovernment, AzureChinaCloud. |  [optional] |
|**clientId** | **String** | Azure client/application id |  [optional] |
|**clientSecret** | **String** | Azure client secret |  [optional] |
|**comment** | **String** | Deprecated - use description |  [optional] |
|**connectionType** | **String** | Type of connection [credentials/cloud-identity] |  [optional] |
|**customField** | **Map&lt;String, String&gt;** | Additional custom fields to associate with the item, to specify multiple fields repeat the argument: --custom-field fieldName1&#x3D;value1 -c fieldName2&#x3D;value2 |  [optional] |
|**description** | **String** | Description of the object |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keepPrevVersion** | **String** | Whether to keep previous version [true/false]. If not set, use default according to account settings |  [optional] |
|**key** | **String** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) |  [optional] |
|**lockOnRead** | **String** | Lock this secret after each successful value read |  [optional] |
|**lockTtl** | **String** | Lock TTL in minutes |  [optional] |
|**maxVersions** | **String** | Set the maximum number of versions, limited by the account settings defaults. |  [optional] |
|**name** | **String** | Target name |  |
|**newName** | **String** | New target name |  [optional] |
|**resourceGroupName** | **String** | The Resource Group name in your Azure subscription |  [optional] |
|**resourceName** | **String** | The name of the relevant Resource |  [optional] |
|**rotateOnUnlock** | **String** | Rotate this secret after it is unlocked |  [optional] |
|**subscriptionId** | **String** | Azure Subscription Id |  [optional] |
|**tenantId** | **String** | Azure tenant id |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**updateVersion** | **Boolean** | Deprecated |  [optional] |
|**useGwCloudIdentity** | **Boolean** | Use the GW&#39;s Cloud IAM [Deprecated: Use connection-type&#x3D;cloud-identity] |  [optional] |



