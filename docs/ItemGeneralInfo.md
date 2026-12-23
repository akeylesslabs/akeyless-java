

# ItemGeneralInfo


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**agenticRules** | [**AgenticRules**](AgenticRules.md) |  |  [optional] |
|**aiConnector** | **Boolean** |  |  [optional] |
|**certIssueDetails** | [**CertificateIssueInfo**](CertificateIssueInfo.md) |  |  [optional] |
|**certificateChainInfo** | [**CertificateChainInfo**](CertificateChainInfo.md) |  |  [optional] |
|**certificateFormat** | **String** |  |  [optional] |
|**certificatesTemplateInfo** | [**CertificateTemplateInfo**](CertificateTemplateInfo.md) |  |  [optional] |
|**classicKeyDetails** | [**ClassicKeyDetailsInfo**](ClassicKeyDetailsInfo.md) |  |  [optional] |
|**clusterGwUrl** | **String** |  |  [optional] |
|**displayMetadata** | **String** |  |  [optional] |
|**dynamicSecretProducerDetails** | [**DynamicSecretProducerInfo**](DynamicSecretProducerInfo.md) |  |  [optional] |
|**expirationEvents** | [**List&lt;CertificateExpirationEvent&gt;**](CertificateExpirationEvent.md) |  |  [optional] |
|**importerInfo** | [**ImporterInfo**](ImporterInfo.md) |  |  [optional] |
|**issuerEndpoints** | [**IssuerEndpoints**](IssuerEndpoints.md) |  |  [optional] |
|**issuerOverviewInfo** | [**IssuerOverviewInfo**](IssuerOverviewInfo.md) |  |  [optional] |
|**lockOnRead** | **Boolean** |  |  [optional] |
|**lockTtl** | **Long** |  |  [optional] |
|**nextRotationEvents** | [**List&lt;NextAutoRotationEvent&gt;**](NextAutoRotationEvent.md) |  |  [optional] |
|**oidcClientInfo** | [**OidcClientInfo**](OidcClientInfo.md) |  |  [optional] |
|**passwordPolicy** | [**PasswordPolicyInfo**](PasswordPolicyInfo.md) |  |  [optional] |
|**pendingRotateOnUnlock** | **Boolean** |  |  [optional] |
|**rotateOnUnlock** | **Boolean** |  |  [optional] |
|**rotatedSecretDetails** | [**RotatedSecretDetailsInfo**](RotatedSecretDetailsInfo.md) |  |  [optional] |
|**secureRemoteAccessDetails** | [**SecureRemoteAccess**](SecureRemoteAccess.md) |  |  [optional] |
|**staticSecretInfo** | [**StaticSecretDetailsInfo**](StaticSecretDetailsInfo.md) |  |  [optional] |
|**tokenizerInfo** | [**TokenizerInfo**](TokenizerInfo.md) |  |  [optional] |
|**toolPermissionsEnforced** | **Boolean** | ToolPermissionsEnforced is reply only and never stored: true when a gateway that enforces tool permissions describes an AI connector. Absent means the process that answered does not enforce them. |  [optional] |
|**toolPermissionsHash** | **String** | ToolPermissionsHash is reply only: the hash of the stored tool permissions, also when none are stored. Send it back as expected_tool_permissions_hash to refuse a save over a newer tree. |  [optional] |
|**toolsAllowed** | **Long** | ToolsAllowed and ToolsTotal are reply only: the top-level tool counts of AgenticRules.ToolPermissions, set when a tree is stored. |  [optional] |
|**toolsTotal** | **Long** |  |  [optional] |



