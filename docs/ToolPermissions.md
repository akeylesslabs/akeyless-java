

# ToolPermissions

Tools holds every tool the admin saw; a tool missing from it is new and blocked. A tool's SubTools hold only the catalog sub-commands whose state differs from their default state, plus every admin-entered open-set entry (remote run programs, Kubernetes custom kinds). Names only, no descriptions.  A non-nil ToolPermissions with no tools asks for the field to be removed.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**tools** | [**List&lt;ToolPermission&gt;**](ToolPermission.md) |  |  [optional] |



