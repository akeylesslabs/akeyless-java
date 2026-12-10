

# TargetCreateSplunk

targetCreateSplunk is a command that creates a new splunk target

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**audience** | **String** | Splunk token audience (required when using token authentication for rotation) |  [optional] |
|**customField** | **Map&lt;String, String&gt;** | Additional custom fields to associate with the item, to specify multiple fields repeat the argument: --custom-field fieldName1&#x3D;value1 -c fieldName2&#x3D;value2 |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**description** | **String** | Description of the object |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**key** | **String** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) |  [optional] |
|**lockOnRead** | **String** | Lock this secret after each successful value read |  [optional] |
|**lockTtl** | **String** | Lock TTL in minutes |  [optional] |
|**maxVersions** | **String** | Set the maximum number of versions, limited by the account settings defaults. |  [optional] |
|**name** | **String** | Target name |  |
|**password** | **String** | Splunk Password (used when authenticating with username/password) |  [optional] |
|**rotateOnUnlock** | **String** | Rotate this secret after it is unlocked |  [optional] |
|**splunkToken** | **String** | Splunk Token (used when authenticating with token) |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**tokenOwner** | **String** | Splunk Token Owner (required when using token authentication for rotation) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**url** | **String** | Splunk server URL |  |
|**useTls** | **Boolean** | Use TLS certificate verification when connecting to the Splunk management API |  [optional] |
|**username** | **String** | Splunk Username (used when authenticating with username/password) |  [optional] |



