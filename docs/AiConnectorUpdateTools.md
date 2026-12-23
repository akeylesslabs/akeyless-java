

# AiConnectorUpdateTools

init and the --tool, --sub-tool and --remove-sub-tool flags scan the connector on the gateway first: names are checked against the scan, and a tool set with --tool moves to the scan's catalog revision. --tools-json and clear do not scan.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**clear** | **Boolean** | Remove the tool permissions, so tools are not restricted |  [optional] |
|**expectedHash** | **String** | Hash of the tool permissions the caller read (tool_permissions_hash of describe-item). The update is refused when they changed since |  [optional] |
|**init** | **Boolean** | Start the tool permissions of a connector that has none: every scanned tool is allowed |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**name** | **String** | Name of the AI connector |  |
|**oauthState** | **String** | State of a finished OAuth sign-in |  [optional] |
|**removeSubTool** | **List&lt;String&gt;** | Stored sub-commands to delete, in tool/sub-command format |  [optional] |
|**subTool** | **List&lt;String&gt;** | Sub-command states in tool/sub-command&#x3D;allowed|blocked format |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**tool** | **List&lt;String&gt;** | Tool states in tool&#x3D;allowed|blocked format |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



