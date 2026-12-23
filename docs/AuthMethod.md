

# AuthMethod


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessDate** | **OffsetDateTime** |  |  [optional] |
|**accessDateDisplay** | **String** |  |  [optional] |
|**accessInfo** | [**AuthMethodAccessInfo**](AuthMethodAccessInfo.md) |  |  [optional] |
|**accountId** | **String** |  |  [optional] |
|**associatedGwIds** | **List&lt;Long&gt;** |  |  [optional] |
|**authMethodAccessId** | **String** |  |  [optional] |
|**authMethodAdditionalData** | [**AuthMethodAdditionalData**](AuthMethodAdditionalData.md) |  |  [optional] |
|**authMethodId** | **Long** |  |  [optional] |
|**authMethodName** | **String** |  |  [optional] |
|**authMethodRolesAssoc** | [**List&lt;AuthMethodRoleAssociation&gt;**](AuthMethodRoleAssociation.md) |  |  [optional] |
|**bookmarkLoginUrlTemplate** | **String** | BookmarkLoginURLTemplate is an OIDC/SAML login URL template for console bookmarks. SaaS-owned methods use {redirect_uri} for client substitution; AuthViaGw embeds the GW console callback. |  [optional] |
|**clientPermissions** | **List&lt;String&gt;** |  |  [optional] |
|**creationDate** | **OffsetDateTime** |  |  [optional] |
|**deleteProtection** | **Boolean** |  |  [optional] |
|**description** | **String** |  |  [optional] |
|**expirationEvents** | [**List&lt;AuthExpirationEvent&gt;**](AuthExpirationEvent.md) |  |  [optional] |
|**isApproved** | **Boolean** |  |  [optional] |
|**modificationDate** | **OffsetDateTime** |  |  [optional] |
|**owner** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** |  |  [optional] |
|**uidExpirationEvents** | [**List&lt;UidExpirationEvent&gt;**](UidExpirationEvent.md) |  |  [optional] |



