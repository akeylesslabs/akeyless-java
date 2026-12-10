

# SshBastionConf


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**allowAgentForwarding** | **Boolean** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts (default false) |  [optional] |
|**allowPortForwarding** | **Boolean** | Allow SSH port forwarding through the bastion (default false) |  [optional] |
|**captureKeystrokes** | **Boolean** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts (default false) |  [optional] |
|**captureOutput** | **Boolean** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded (default true) |  [optional] |
|**hideSessionRecording** | **Boolean** |  |  [optional] |
|**kexalgs** | **String** |  |  [optional] |
|**logForwarding** | [**LogForwardingConfigPart**](LogForwardingConfigPart.md) |  |  [optional] |
|**maskPatterns** | **List&lt;String&gt;** | Additional RE2 regular expressions for redacting values from SSH session logs |  [optional] |
|**maskSecrets** | **Boolean** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] (default true) |  [optional] |
|**recordingLocked** | **List&lt;String&gt;** | Recording settings fixed by a bastion&#39;s deployment configuration, shown read only. Ignored on update |  [optional] |
|**sessionTermination** | [**SshBastionSessionTermination**](SshBastionSessionTermination.md) |  |  [optional] |



