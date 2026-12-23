

# UpdateRole


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**addTag** | **List&lt;String&gt;** | List of the new tags that will be attached to this object |  [optional] |
|**analyticsAccess** | **String** | Allow this role to view analytics. Currently only &#39;none&#39;, &#39;own&#39;, &#39;all&#39; values are supported, allowing associated auth methods to view reports produced by the same auth methods. |  [optional] |
|**approveAccessRequest** | **String** | Allow this role to approve Access Requests for items. Currently only &#39;none&#39;, &#39;scoped&#39; and &#39;all&#39; values are supported. The tier controls how broadly the approver may list Auth Methods; neither tier lets them grant permissions they do not already hold on the requested item or target. |  [optional] |
|**araReportsAccess** | **String** | Allow this role to view Agentic Runtime Authority Dashboard. Currently only &#39;none&#39;, &#39;scoped&#39;, &#39;all&#39; values are supported. |  [optional] |
|**auditAccess** | **String** | Allow this role to view audit logs. Currently only &#39;none&#39;, &#39;own&#39;, &#39;scoped&#39; and &#39;all&#39; values are supported, allowing associated auth methods to view audit logs produced by the same auth methods. |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**description** | **String** | Description of the object |  [optional] |
|**eventCenterAccess** | **String** | Allow this role to view Event Center. Currently only &#39;none&#39;, &#39;scoped&#39; and &#39;all&#39; values are supported |  [optional] |
|**eventForwarderAccess** | **String** | Allow this role to manage Event Forwarders. Currently only &#39;none&#39; and &#39;all&#39; values are supported. |  [optional] |
|**gwAnalyticsAccess** | **String** | Allow this role to view gw analytics. Currently only &#39;none&#39;, &#39;scoped&#39;, &#39;all&#39; values are supported, allowing associated auth methods to view reports produced by the same auth methods. |  [optional] |
|**isiAccess** | **String** | Allow this role to access Identity &amp; Secrets Intelligence. Currently only &#39;none&#39;, &#39;scoped&#39; and &#39;all&#39; values are supported. |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**name** | **String** | Role name |  |
|**newComment** | **String** | Deprecated - use description |  [optional] |
|**newName** | **String** | New Role name |  [optional] |
|**reverseRbacAccess** | **String** | Allow this role to view Reverse RBAC. Supported values: &#39;scoped&#39;, &#39;all&#39;. |  [optional] |
|**rmTag** | **List&lt;String&gt;** | List of the existing tags that will be removed from this object |  [optional] |
|**sraReportsAccess** | **String** | Allow this role to view SRA Clusters. Currently only &#39;none&#39;, &#39;scoped&#39;, &#39;all&#39; values are supported. |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**unlockSecrets** | **String** | Allow this role to force-unlock locked secrets. Currently only &#39;none&#39;, &#39;scoped&#39; and &#39;all&#39; values are supported. |  [optional] |
|**usageReportsAccess** | **String** | Allow this role to view Usage Report. Currently only &#39;none&#39; and &#39;all&#39; values are supported. |  [optional] |



