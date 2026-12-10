

# UpdateDBTarget

updateDBTarget is a command that updates an existing target. [Deprecated: Use target-update-db command]

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**azureClientId** | **String** | (Optional) Client id (relevant for \&quot;cloud-service-provider\&quot; only) |  [optional] |
|**azureClientSecret** | **String** | (Optional) Client secret (relevant for \&quot;cloud-service-provider\&quot; only) |  [optional] |
|**azureTenantId** | **String** | (Optional) Tenant id (relevant for \&quot;cloud-service-provider\&quot; only) |  [optional] |
|**clientCertificate** | **String** | Client certificate for mutual TLS |  [optional] |
|**clientKeyPassphrase** | **String** | Client private key passphrase for mutual TLS |  [optional] |
|**clientPrivateKey** | **String** | Client private key for mutual TLS |  [optional] |
|**cloudServiceProvider** | **String** | (Optional) Cloud service provider (currently only supports Azure) |  [optional] |
|**clusterMode** | **Boolean** | Cluster Mode |  [optional] |
|**comment** | **String** | Deprecated - use description |  [optional] |
|**connectionType** | **String** | Type of connection to mssql database [credentials/cloud-identity/wallet/parent-target] |  |
|**dbName** | **String** |  |  [optional] |
|**dbServerCertificates** | **String** | (Optional) DB server certificates |  [optional] |
|**dbServerName** | **String** | (Optional) Server name for certificate verification |  [optional] |
|**dbType** | **String** |  |  |
|**description** | **String** | Description of the object |  [optional] |
|**enableMtls** | **Boolean** | Enable mutual TLS |  [optional] |
|**host** | **String** |  |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keepPrevVersion** | **String** | Whether to keep previous version [true/false]. If not set, use default according to account settings |  [optional] |
|**key** | **String** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) |  [optional] |
|**lockOnRead** | **String** | Lock this secret after each successful value read |  [optional] |
|**lockTtl** | **String** | Lock TTL in minutes |  [optional] |
|**maxVersions** | **String** | Set the maximum number of versions, limited by the account settings defaults. |  [optional] |
|**mongodbAtlas** | **Boolean** |  |  [optional] |
|**mongodbAtlasApiPrivateKey** | **String** | MongoDB Atlas private key |  [optional] |
|**mongodbAtlasApiPublicKey** | **String** | MongoDB Atlas public key |  [optional] |
|**mongodbAtlasProjectId** | **String** | MongoDB Atlas project ID |  [optional] |
|**mongodbDefaultAuthDb** | **String** | MongoDB server default authentication database |  [optional] |
|**mongodbUriOptions** | **String** | MongoDB server URI options |  [optional] |
|**name** | **String** | Target name |  |
|**newName** | **String** | New target name |  [optional] |
|**oracleFailoverTimeout** | **Long** | Connection timeout per host in seconds, 1-60 (default 3). Requires --oracle-standby-host. |  [optional] |
|**oracleServiceName** | **String** | Oracle db service name |  [optional] |
|**oracleStandbyHost** | **String** | Standby DB host. Setting it turns on Primary + Standby mode. On update, the standby flags replace the stored standby. |  [optional] |
|**oracleStandbyPort** | **String** |  |  [optional] |
|**oracleStandbyRemove** | **Boolean** | Remove the standby and return the target to Single Host mode (update only). |  [optional] |
|**oracleStandbyService** | **String** |  |  [optional] |
|**oracleWalletLoginType** | **String** | Oracle Wallet login type (password/mtls) |  [optional] |
|**oracleWalletP12FileData** | **String** | Oracle wallet p12 file data in base64 |  [optional] |
|**oracleWalletSsoFileData** | **String** | Oracle wallet sso file data in base64 |  [optional] |
|**parentTargetName** | **String** | Name of the parent target, relevant only when connection-type is parent-target |  [optional] |
|**port** | **String** |  |  [optional] |
|**pwd** | **String** |  |  [optional] |
|**rotateOnUnlock** | **String** | Rotate this secret after it is unlocked |  [optional] |
|**skipServerNameValidation** | **String** | (Optional) Skip server name verification |  [optional] |
|**snowflakeAccount** | **String** |  |  [optional] |
|**snowflakeApiPrivateKey** | **String** | RSA Private key (base64 encoded) |  [optional] |
|**snowflakeApiPrivateKeyPassword** | **String** | The Private key passphrase |  [optional] |
|**ssl** | **Boolean** | Enable/Disable SSL [true/false] |  [optional] |
|**sslCertificate** | **String** | SSL connection certificate |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**updateVersion** | **Boolean** | Deprecated |  [optional] |
|**userName** | **String** |  |  [optional] |



