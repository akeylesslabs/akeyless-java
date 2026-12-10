

# GatewayUpdateRemoteAccess

gatewayUpdateRemoteAccess is a command that update remote access config

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**allowAgentForwarding** | **String** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts [true/false] |  [optional] |
|**allowPortForwarding** | **String** | Allow SSH port forwarding through the bastion [true/false] |  [optional] |
|**allowedAccessIds** | **List&lt;String&gt;** | Access ID allowed to open Remote Access sessions. Repeat the flag to list several. When the list is not empty, only the listed access IDs can connect. Pass an empty value to clear the list |  [optional] |
|**allowedSshUrl** | **String** | Specify a valid SSH-URL to tunnel to SSH session |  [optional] |
|**allowedUrls** | **String** | List of valid URLs to redirect from the Portal back to the remote access server (in a comma-delimited list) |  [optional] |
|**blockedAccessIds** | **List&lt;String&gt;** | Access ID refused Remote Access sessions, even when allowed. Repeat the flag to list several. Pass an empty value to clear the list |  [optional] |
|**captureKeystrokes** | **String** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts [true/false] |  [optional] |
|**captureOutput** | **String** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded [true/false] |  [optional] |
|**defaultSessionTtlMinutes** | **String** | Default session TTL in minutes |  [optional] |
|**hideSessionRecording** | **String** | Specifies whether to show/hide if the session is currently recorded [true/false] |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**kexalgs** | **String** | Decide which algorithm will be used as part of the SSH initial hand-shake process |  [optional] |
|**keyboardLayout** | **String** | Enable support for additional keyboard layouts |  [optional] |
|**legacySshAlgorithm** | **String** | Signs SSH certificates using legacy ssh-rsa-cert-01@openssh.com signing algorithm [true/false] |  [optional] |
|**maskPatterns** | **List&lt;String&gt;** | An additional RE2 regular expression for redacting values from SSH session logs. Repeat the flag to add more patterns, or pass an empty value to remove all custom patterns |  [optional] |
|**maskSecrets** | **String** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] [true/false] |  [optional] |
|**rdpTargetConfiguration** | **String** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email |  [optional] |
|**sshTargetConfiguration** | **String** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



