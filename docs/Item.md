

# Item


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessDate** | **OffsetDateTime** |  |  [optional] |
|**accessDateDisplay** | **String** |  |  [optional] |
|**accessRequestStatus** | **String** |  |  [optional] |
|**autoRotate** | **Boolean** |  |  [optional] |
|**bastionDetails** | [**BastionsList**](BastionsList.md) |  |  [optional] |
|**certIssuerScepRaKeyName** | **String** |  |  [optional] |
|**certIssuerSignerKeyName** | **String** |  |  [optional] |
|**certificateIssueDetails** | [**CertificateIssueInfo**](CertificateIssueInfo.md) |  |  [optional] |
|**certificates** | **String** |  |  [optional] |
|**clientPermissions** | **List&lt;String&gt;** |  |  [optional] |
|**creationDate** | **OffsetDateTime** |  |  [optional] |
|**customerFragmentId** | **String** |  |  [optional] |
|**deleteProtection** | **Boolean** |  |  [optional] |
|**deletionDate** | **OffsetDateTime** |  |  [optional] |
|**displayId** | **String** |  |  [optional] |
|**fileDownload** | [**FileDownloadInstructions**](FileDownloadInstructions.md) |  |  [optional] |
|**gatewayDetails** | [**List&lt;GatewayDetailsForItemReplyObj&gt;**](GatewayDetailsForItemReplyObj.md) |  |  [optional] |
|**isAccessRequestEnabled** | **Boolean** |  |  [optional] |
|**isEnabled** | **Boolean** |  |  [optional] |
|**itemAccessibility** | **Long** |  |  [optional] |
|**itemCustomFieldsDetails** | [**List&lt;ItemCustomFieldsDetails&gt;**](ItemCustomFieldsDetails.md) |  |  [optional] |
|**itemGeneralInfo** | [**ItemGeneralInfo**](ItemGeneralInfo.md) |  |  [optional] |
|**itemId** | **Long** |  |  [optional] |
|**itemMetadata** | **String** |  |  [optional] |
|**itemName** | **String** |  |  [optional] |
|**itemSize** | **Long** |  |  [optional] |
|**itemState** | **String** | ItemState defines the different states an Item can be in |  [optional] |
|**itemSubType** | **String** |  |  [optional] |
|**itemTags** | **List&lt;String&gt;** |  |  [optional] |
|**itemTargetsAssoc** | [**List&lt;ItemTargetAssociation&gt;**](ItemTargetAssociation.md) |  |  [optional] |
|**itemType** | **String** |  |  [optional] |
|**itemVersions** | [**List&lt;ItemVersion&gt;**](ItemVersion.md) |  |  [optional] |
|**lastAccessRequestStatus** | **String** |  |  [optional] |
|**lastRotationDate** | **OffsetDateTime** |  |  [optional] |
|**lastVersion** | **Integer** |  |  [optional] |
|**linkedDetails** | [**LinkedDetails**](LinkedDetails.md) |  |  [optional] |
|**lockingInfo** | [**LockingInfo**](LockingInfo.md) |  |  [optional] |
|**modificationDate** | **OffsetDateTime** |  |  [optional] |
|**nextRotationDate** | **OffsetDateTime** |  |  [optional] |
|**protectionKeyName** | **String** |  |  [optional] |
|**protectionKeyType** | **String** |  |  [optional] |
|**publicValue** | **String** |  |  [optional] |
|**rotationInterval** | **Long** |  |  [optional] |
|**rotatorTargetWithCustomerFragment** | **Boolean** | For rotated secrets with rotator type target: whether the protection key of the associated target&#39;s current version, which protects the rotated credentials, is backed by a customer fragment. Older target versions keep the key they were saved with. The key name is not returned on purpose: a caller of describe-item may not be allowed to describe the target or its key |  [optional] |
|**sharedBy** | [**RuleAssigner**](RuleAssigner.md) |  |  [optional] |
|**targetVersions** | [**List&lt;TargetItemVersion&gt;**](TargetItemVersion.md) |  |  [optional] |
|**uscSyncAssociatedItems** | [**List&lt;ItemUSCSyncAssociation&gt;**](ItemUSCSyncAssociation.md) | for USC item, hold rotated-secrets that are associated to him for rotated-secret, holds the associated USCs |  [optional] |
|**withCustomerFragment** | **Boolean** |  |  [optional] |



