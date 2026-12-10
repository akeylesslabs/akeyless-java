

# ARAAllowedHosts

The three field groups have different lifetimes, and a client that saves back what it read must get the same stored result: Stored: HostProviderType always, Hosts in explicit mode, TargetIDs in target mode. Nothing else reaches the DB. Request only: Targets, the linked-target names in target mode. TargetIDs sent by a client is ignored and overwritten from the resolved names. Reply only (describe-item): Targets, and in target mode Hosts and TargetHosts expanded from the linked targets.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hostProviderType** | **String** |  |  [optional] |
|**hosts** | **List&lt;String&gt;** |  |  [optional] |
|**targetHosts** | [**List&lt;TargetNameWithHosts&gt;**](TargetNameWithHosts.md) |  |  [optional] |
|**targetIds** | **List&lt;Long&gt;** |  |  [optional] |
|**targets** | **List&lt;String&gt;** |  |  [optional] |



