

# DSProducerDetails


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessKey** | **String** |  |  [optional] |
|**accessKeyId** | **String** |  |  [optional] |
|**accessTokenManagerId** | **String** |  |  [optional] |
|**aclRules** | **List&lt;String&gt;** |  |  [optional] |
|**active** | **Boolean** |  |  [optional] |
|**adminName** | **String** |  |  [optional] |
|**adminPwd** | **String** |  |  [optional] |
|**adminRotationIntervalDays** | **Long** |  |  [optional] |
|**administrativePort** | **String** |  |  [optional] |
|**aerospikeAdminUsername** | **String** |  |  [optional] |
|**aerospikeClientCertificate** | **String** |  |  [optional] |
|**aerospikeClientId** | **String** |  |  [optional] |
|**aerospikeClientPrivateKey** | **String** |  |  [optional] |
|**aerospikeClientSecret** | **String** |  |  [optional] |
|**aerospikeCloud** | **Boolean** |  |  [optional] |
|**aerospikeClusterId** | **String** |  |  [optional] |
|**aerospikeDbServerName** | **String** |  |  [optional] |
|**aerospikeEnableMtls** | **Boolean** |  |  [optional] |
|**aerospikeHostname** | **String** |  |  [optional] |
|**aerospikeNamespace** | **String** |  |  [optional] |
|**aerospikePassword** | **String** |  |  [optional] |
|**aerospikePort** | **String** |  |  [optional] |
|**aerospikeRoles** | **List&lt;String&gt;** |  |  [optional] |
|**aerospikeSkipServerNameValidation** | **String** |  |  [optional] |
|**aerospikeSslConnectionCertificate** | **String** |  |  [optional] |
|**aerospikeSslConnectionMode** | **Boolean** |  |  [optional] |
|**agenticRules** | [**AgenticRules**](AgenticRules.md) |  |  [optional] |
|**alicloudAccessMode** | **String** |  |  [optional] |
|**alicloudExternalId** | **String** |  |  [optional] |
|**alicloudRoleArns** | **String** |  |  [optional] |
|**alicloudSessionPolicy** | **String** |  |  [optional] |
|**alicloudSetSourceIdentity** | **Boolean** |  |  [optional] |
|**alicloudSite** | **String** |  |  [optional] |
|**alicloudUserConsoleAccess** | **Boolean** |  |  [optional] |
|**alicloudUserGroups** | **String** |  |  [optional] |
|**alicloudUserInlinePolicy** | **String** |  |  [optional] |
|**alicloudUserPolicies** | **String** |  |  [optional] |
|**alicloudUserProgrammaticAccess** | **Boolean** |  |  [optional] |
|**apiKey** | **String** |  |  [optional] |
|**apiKeyId** | **String** |  |  [optional] |
|**artifactoryAdminApikey** | **String** |  |  [optional] |
|**artifactoryAdminUsername** | **String** |  |  [optional] |
|**artifactoryBaseUrl** | **String** |  |  [optional] |
|**artifactoryTokenAudience** | **String** |  |  [optional] |
|**artifactoryTokenScope** | **String** |  |  [optional] |
|**authMode** | **String** | AuthMode selects how this target authenticates. Empty (default) uses ApiKey as a static bearer token against BaseURL, matching all pre-existing behavior. OpenAIAuthModeChatGPTOAuth instead uses the OAuth* fields below. |  [optional] |
|**authorizationPort** | **String** |  |  [optional] |
|**awsAccessKeyId** | **String** |  |  [optional] |
|**awsAccessMode** | **String** |  |  [optional] |
|**awsExternalId** | **String** |  |  [optional] |
|**awsRegion** | **String** |  |  [optional] |
|**awsRoleArns** | **String** |  |  [optional] |
|**awsSecretAccessKey** | **String** |  |  [optional] |
|**awsSessionTags** | **String** |  |  [optional] |
|**awsSessionToken** | **String** |  |  [optional] |
|**awsTransitiveTagKeys** | **String** |  |  [optional] |
|**awsUserConsoleAccess** | **Boolean** |  |  [optional] |
|**awsUserGroups** | **String** |  |  [optional] |
|**awsUserName** | **String** |  |  [optional] |
|**awsUserPolicies** | **String** |  |  [optional] |
|**awsUserProgrammaticAccess** | **Boolean** |  |  [optional] |
|**azureAdministrativeUnit** | **String** |  |  [optional] |
|**azureAppObjectId** | **String** |  |  [optional] |
|**azureClientId** | **String** |  |  [optional] |
|**azureClientSecret** | **String** |  |  [optional] |
|**azureCloud** | **String** |  |  [optional] |
|**azureFixedUserNameSubClaimKey** | **String** |  |  [optional] |
|**azureFixedUserOnly** | **Boolean** |  |  [optional] |
|**azureResourceGroupName** | **String** |  |  [optional] |
|**azureResourceName** | **String** |  |  [optional] |
|**azureSubscriptionId** | **String** |  |  [optional] |
|**azureTenantId** | **String** |  |  [optional] |
|**azureUserGroupsObjId** | **String** |  |  [optional] |
|**azureUserPortalAccess** | **Boolean** |  |  [optional] |
|**azureUserProgrammaticAccess** | **Boolean** |  |  [optional] |
|**azureUserRolesTemplateId** | **String** |  |  [optional] |
|**azureUsername** | **String** |  |  [optional] |
|**blockParentTargetAccess** | **Boolean** |  |  [optional] |
|**cassandraCreationStatements** | **String** |  |  [optional] |
|**chefOrganizations** | **String** |  |  [optional] |
|**chefServerAccessMode** | **String** |  |  [optional] |
|**chefServerHostName** | **String** |  |  [optional] |
|**chefServerKey** | **String** |  |  [optional] |
|**chefServerPort** | **String** |  |  [optional] |
|**chefServerUrl** | **String** |  |  [optional] |
|**chefServerUsername** | **String** |  |  [optional] |
|**chefSkipSsl** | **Boolean** |  |  [optional] |
|**clientAuthenticationType** | **String** |  |  [optional] |
|**clientCertificate** | **String** | (Optional) ClientCertificate defines the client certificate for mutual TLS. Must be base64 certificate loaded by UI using file loader field |  [optional] |
|**clientKeyPassphrase** | **String** | (Optional) ClientKeyPassphrase defines the passphrase for the client private key |  [optional] |
|**clientPrivateKey** | **String** | (Optional) ClientPrivateKey defines the client private key for mutual TLS. Must be base64 private key loaded by UI using file loader field |  [optional] |
|**cloudServiceProvider** | **String** |  |  [optional] |
|**clusterMode** | **Boolean** |  |  [optional] |
|**connectionType** | **String** |  |  [optional] |
|**createSyncUrl** | **String** |  |  [optional] |
|**customFields** | **Map&lt;String, String&gt;** |  |  [optional] |
|**dbClientId** | **String** |  |  [optional] |
|**dbClientSecret** | **String** |  |  [optional] |
|**dbHostName** | **String** |  |  [optional] |
|**dbIsolationLevel** | **String** |  |  [optional] |
|**dbMaxIdleConns** | **String** |  |  [optional] |
|**dbMaxOpenConns** | **String** |  |  [optional] |
|**dbName** | **String** |  |  [optional] |
|**dbPort** | **String** |  |  [optional] |
|**dbPrivateKey** | **String** | (Optional) Private Key in PEM format |  [optional] |
|**dbPrivateKeyPassphrase** | **String** |  |  [optional] |
|**dbPwd** | **String** |  |  [optional] |
|**dbServerCertificates** | **String** | (Optional) DBServerCertificates defines the set of root certificate authorities that clients use when verifying server certificates. If DBServerCertificates is empty, TLS uses the host&#39;s root CA set. |  [optional] |
|**dbServerName** | **String** | (Optional) ServerName is used to verify the hostname on the returned certificates unless InsecureSkipVerify is given. It is also included in the client&#39;s handshake to support virtual hosting unless it is an IP address. |  [optional] |
|**dbTenantId** | **String** |  |  [optional] |
|**dbUserName** | **String** |  |  [optional] |
|**deleteProtection** | **Boolean** |  |  [optional] |
|**dynamicSecretId** | **Long** |  |  [optional] |
|**dynamicSecretKey** | **String** |  |  [optional] |
|**dynamicSecretName** | **String** |  |  [optional] |
|**dynamicSecretType** | **String** |  |  [optional] |
|**eksAccessKeyId** | **String** |  |  [optional] |
|**eksAssumeRole** | **String** |  |  [optional] |
|**eksClusterCaCertificate** | **String** |  |  [optional] |
|**eksClusterEndpoint** | **String** |  |  [optional] |
|**eksClusterName** | **String** |  |  [optional] |
|**eksRegion** | **String** |  |  [optional] |
|**eksSecretAccessKey** | **String** |  |  [optional] |
|**enableAdminRotation** | **Boolean** |  |  [optional] |
|**enableMtls** | **Boolean** | (Optional) EnableMTLS defines if mutual TLS will be used to connect to DB |  [optional] |
|**enforceReplayPrevention** | **Boolean** | relevant for PRIVATE_KEY_JWT client authentication type |  [optional] |
|**expirationDate** | **OffsetDateTime** |  |  [optional] |
|**externallyProvidedUser** | **String** |  |  [optional] |
|**failureMessage** | **String** |  |  [optional] |
|**fixedUserOnly** | **String** |  |  [optional] |
|**gcpAccessType** | **String** |  |  [optional] |
|**gcpFixedUserClaimKeyname** | **String** |  |  [optional] |
|**gcpKeyAlgo** | **String** |  |  [optional] |
|**gcpProjectId** | **String** |  |  [optional] |
|**gcpRoleBindings** | **Map&lt;String, List&lt;String&gt;&gt;** |  |  [optional] |
|**gcpRoleNames** | **String** |  |  [optional] |
|**gcpServiceAccountEmail** | **String** | GCPServiceAccountEmail overrides the deprecated field from the target |  [optional] |
|**gcpServiceAccountKey** | **String** |  |  [optional] |
|**gcpServiceAccountKeyBase64** | **String** |  |  [optional] |
|**gcpServiceAccountKeyId** | **String** |  |  [optional] |
|**gcpServiceAccountType** | **String** |  |  [optional] |
|**gcpTmpServiceAccountName** | **String** |  |  [optional] |
|**gcpTokenLifetime** | **String** |  |  [optional] |
|**gcpTokenScope** | **String** |  |  [optional] |
|**gcpTokenType** | **String** |  |  [optional] |
|**githubAppId** | **Long** |  |  [optional] |
|**githubAppPrivateKey** | **String** |  |  [optional] |
|**githubBaseUrl** | **String** |  |  [optional] |
|**githubInstallationId** | **Long** |  |  [optional] |
|**githubInstallationTokenPermissions** | **Map&lt;String, String&gt;** |  |  [optional] |
|**githubInstallationTokenRepositories** | **List&lt;String&gt;** |  |  [optional] |
|**githubInstallationTokenRepositoriesIds** | **List&lt;Long&gt;** |  |  [optional] |
|**githubOrganizationName** | **String** |  |  [optional] |
|**githubRepositoryPath** | **String** |  |  [optional] |
|**gitlabAccessToken** | **String** |  |  [optional] |
|**gitlabAccessType** | **String** |  |  [optional] |
|**gitlabCertificate** | **String** |  |  [optional] |
|**gitlabGroupName** | **String** |  |  [optional] |
|**gitlabProjectName** | **String** |  |  [optional] |
|**gitlabRole** | **String** |  |  [optional] |
|**gitlabTokenScope** | **List&lt;String&gt;** |  |  [optional] |
|**gitlabUrl** | **String** |  |  [optional] |
|**gkeClusterCaCertificate** | **String** |  |  [optional] |
|**gkeClusterEndpoint** | **String** |  |  [optional] |
|**gkeClusterName** | **String** |  |  [optional] |
|**gkeServiceAccountKey** | **String** |  |  [optional] |
|**gkeServiceAccountName** | **String** |  |  [optional] |
|**googleWorkspaceAccessMode** | **String** |  |  [optional] |
|**googleWorkspaceAdminName** | **String** |  |  [optional] |
|**googleWorkspaceFixedUserNameSubClaimKey** | **String** |  |  [optional] |
|**googleWorkspaceGroupName** | **String** |  |  [optional] |
|**googleWorkspaceGroupRole** | **String** |  |  [optional] |
|**googleWorkspaceRoleName** | **String** |  |  [optional] |
|**googleWorkspaceRoleScope** | **String** |  |  [optional] |
|**graceRotatedSecretKey** | **String** |  |  [optional] |
|**grantTypes** | **List&lt;String&gt;** |  |  [optional] |
|**groups** | **String** |  |  [optional] |
|**gwCloudIdentityExternalIdOpt** | [**AWSGatewayCloudIdentityExternalIdOpt**](AWSGatewayCloudIdentityExternalIdOpt.md) |  |  [optional] |
|**hanadbCreationStatements** | **String** |  |  [optional] |
|**hanadbRevocationStatements** | **String** |  |  [optional] |
|**hostName** | **String** |  |  [optional] |
|**hostPort** | **String** |  |  [optional] |
|**implementationType** | **String** |  |  [optional] |
|**isFixedUser** | **String** |  |  [optional] |
|**issuer** | **String** | relevant for CLIENT_TLS_CERTIFICATE client authentication type |  [optional] |
|**itemCustomFieldsDetails** | [**List&lt;ItemCustomFieldsDetails&gt;**](ItemCustomFieldsDetails.md) |  |  [optional] |
|**itemTargetsAssoc** | [**List&lt;ItemTargetAssociation&gt;**](ItemTargetAssociation.md) |  |  [optional] |
|**jwks** | **String** |  |  [optional] |
|**jwksUrl** | **String** |  |  [optional] |
|**k8sAllowedNamespaces** | **String** | comma-separated list of allowed namespaces. Can hold just * which signifies that any namespace is allowed |  [optional] |
|**k8sAuthType** | **String** |  |  [optional] |
|**k8sBearerToken** | **String** |  |  [optional] |
|**k8sClientCertData** | **String** | For K8s Client certificates authentication |  [optional] |
|**k8sClientKeyData** | **String** |  |  [optional] |
|**k8sClusterCaCertificate** | **String** |  |  [optional] |
|**k8sClusterEndpoint** | **String** |  |  [optional] |
|**k8sClusterName** | **String** |  |  [optional] |
|**k8sDynamicMode** | **Boolean** | when native k8s is in dynamic mode, user can define allowed namespaces, K8sServiceAccount doesn&#39;t exist from the start and will only be created at time of getting dynamic secret value By default dynamic mode is false and producer behaves like it did before |  [optional] |
|**k8sMultipleDocYamlTempDefinition** | **List&lt;Integer&gt;** | Yaml definition for creation of temporary objects. Field that can hold multiple docs from which following will be extracted: ServiceAccount, Role/ClusterRole and RoleBinding/ClusterRoleBinding. If ServiceAccount not specified - it will be generated automatically |  [optional] |
|**k8sNamespace** | **String** |  |  [optional] |
|**k8sRoleName** | **String** | Name of the pre-existing Role or ClusterRole to bind a generated service account to. |  [optional] |
|**k8sRoleType** | **String** |  |  [optional] |
|**k8sServiceAccount** | **String** |  |  [optional] |
|**lastAdminRotation** | **Long** |  |  [optional] |
|**ldapAudience** | **String** |  |  [optional] |
|**ldapBindDn** | **String** |  |  [optional] |
|**ldapBindPassword** | **String** |  |  [optional] |
|**ldapCertificate** | **String** |  |  [optional] |
|**ldapFixedUserNameSubClaimKey** | **String** |  |  [optional] |
|**ldapFixedUserType** | **String** |  |  [optional] |
|**ldapGroupDn** | **String** |  |  [optional] |
|**ldapTokenExpiration** | **String** |  |  [optional] |
|**ldapUrl** | **String** |  |  [optional] |
|**ldapUserAttr** | **String** |  |  [optional] |
|**ldapUserDn** | **String** |  |  [optional] |
|**ldapUsername** | **String** |  |  [optional] |
|**metadata** | **String** |  |  [optional] |
|**mongodbAtlasApiPrivateKey** | **String** |  |  [optional] |
|**mongodbAtlasApiPublicKey** | **String** |  |  [optional] |
|**mongodbAtlasProjectId** | **String** | mongodb atlas fields |  [optional] |
|**mongodbCustomData** | **String** |  |  [optional] |
|**mongodbDbName** | **String** | common fields |  [optional] |
|**mongodbDefaultAuthDb** | **String** |  |  [optional] |
|**mongodbHostPort** | **String** |  |  [optional] |
|**mongodbIsAtlas** | **Boolean** |  |  [optional] |
|**mongodbPassword** | **String** |  |  [optional] |
|**mongodbRoles** | **String** | common fields |  [optional] |
|**mongodbScopes** | **String** |  |  [optional] |
|**mongodbUriConnection** | **String** | mongodb fields |  [optional] |
|**mongodbUriOptions** | **String** |  |  [optional] |
|**mongodbUsername** | **String** |  |  [optional] |
|**mssqlAllowedDbNames** | **String** | Comma-separated list of allowed DB names for runtime selection when fetching the secret value. Empty string &#x3D;&gt; use target DB name only (no override allowed) \&quot;*\&quot; &#x3D;&gt; any DB name is allowed One or more names &#x3D;&gt; user must select one of the provided names |  [optional] |
|**mssqlCreationStatements** | **String** |  |  [optional] |
|**mssqlRevocationStatements** | **String** |  |  [optional] |
|**mysqlCreationStatements** | **String** |  |  [optional] |
|**mysqlRevocationStatements** | **String** |  |  [optional] |
|**oauthAccessToken** | **String** | OAuthAccessToken is the current ChatGPT-issued access token (the &#x60;tokens.access_token&#x60; field of the customer&#39;s local auth.json). Akeyless refreshes this automatically; do not treat it as long-lived. |  [optional] |
|**oauthAccountId** | **String** | OAuthAccountID is the ChatGPT workspace/account id (&#x60;tokens.account_id&#x60; in auth.json), required on every request to the ChatGPT backend. |  [optional] |
|**oauthLastRefresh** | **String** | OAuthLastRefresh is the RFC3339 timestamp of the last successful Akeyless-performed refresh; used as a fallback expiry heuristic when the access token&#39;s JWT exp claim can&#39;t be parsed. |  [optional] |
|**oauthRefreshToken** | **String** | OAuthRefreshToken mints new access tokens. It rotates on every refresh - Akeyless persists the new value after each successful refresh, so the previous value becomes invalid. |  [optional] |
|**openaiUrl** | **String** |  |  [optional] |
|**oracleCreationStatements** | **String** |  |  [optional] |
|**oracleRevocationStatements** | **String** |  |  [optional] |
|**oracleStandbyDetails** | [**OracleStandbyDetails**](OracleStandbyDetails.md) |  |  [optional] |
|**oracleWalletDetails** | [**WalletDetails**](WalletDetails.md) |  |  [optional] |
|**organizationId** | **String** |  |  [optional] |
|**password** | **String** |  |  [optional] |
|**passwordLength** | **Long** |  |  [optional] |
|**passwordPolicy** | **String** |  |  [optional] |
|**passwordPolicyInfo** | [**PasswordPolicyInfo**](PasswordPolicyInfo.md) |  |  [optional] |
|**payload** | **String** |  |  [optional] |
|**pingUrl** | **String** |  |  [optional] |
|**postgresCreationStatements** | **String** |  |  [optional] |
|**postgresRevocationStatements** | **String** |  |  [optional] |
|**preserveExistingPasswordSettings** | **Boolean** | Internal marker for DS update flows: when true, keep the persisted password settings and merge explicit rule updates on top. |  [optional] |
|**privilegedUser** | **String** |  |  [optional] |
|**projectId** | **String** |  |  [optional] |
|**rabbitmqServerPassword** | **String** |  |  [optional] |
|**rabbitmqServerUri** | **String** |  |  [optional] |
|**rabbitmqServerUser** | **String** |  |  [optional] |
|**rabbitmqUserConfPermission** | **String** |  |  [optional] |
|**rabbitmqUserReadPermission** | **String** |  |  [optional] |
|**rabbitmqUserTags** | **String** |  |  [optional] |
|**rabbitmqUserVhost** | **String** |  |  [optional] |
|**rabbitmqUserWritePermission** | **String** |  |  [optional] |
|**rdpFixedUserNameSubClaimKey** | **String** |  |  [optional] |
|**redirectUris** | **List&lt;String&gt;** |  |  [optional] |
|**redshiftCreationStatements** | **String** |  |  [optional] |
|**region** | **String** |  |  [optional] |
|**restrictedScopes** | **List&lt;String&gt;** |  |  [optional] |
|**revokeSyncUrl** | **String** |  |  [optional] |
|**rotateSyncUrl** | **String** |  |  [optional] |
|**scopes** | **List&lt;String&gt;** |  |  [optional] |
|**secureRemoteAccessDetails** | [**SecureRemoteAccess**](SecureRemoteAccess.md) |  |  [optional] |
|**sessionExtensionWarnIntervalMin** | **Long** |  |  [optional] |
|**sfAccount** | **String** |  |  [optional] |
|**sfAuthMode** | **String** |  |  [optional] |
|**sfKeyAlgo** | **String** |  |  [optional] |
|**sfUserRole** | **String** | generated  users info |  [optional] |
|**sfWarehouseName** | **String** |  |  [optional] |
|**shouldStop** | **String** | TODO delete this after migration |  [optional] |
|**signingAlgorithm** | **String** |  |  [optional] |
|**skipDryRun** | **Boolean** |  |  [optional] |
|**skipServerNameValidation** | **String** | (Optional) SkipServerNameValidation disables server name verification while still validating the certificate chain. Postgres treats empty as legacy \&quot;skip hostname validation\&quot;; MySQL treats empty as false. |  [optional] |
|**sslConnectionCertificate** | **String** | (Optional) SSLConnectionCertificate defines the certificate for SSL connection. Must be base64 certificate loaded by UI using file loader field |  [optional] |
|**sslConnectionMode** | **Boolean** | (Optional) SSLConnectionMode defines if SSL mode will be used to connect to DB |  [optional] |
|**subjectDn** | **String** |  |  [optional] |
|**tags** | **List&lt;String&gt;** |  |  [optional] |
|**timeoutSeconds** | **Long** |  |  [optional] |
|**useGwCloudIdentity** | **Boolean** |  |  [optional] |
|**useGwServiceAccount** | **Boolean** |  |  [optional] |
|**userName** | **String** |  |  [optional] |
|**userPassword** | **String** |  |  [optional] |
|**userPrincipalName** | **String** |  |  [optional] |
|**userTtl** | **String** |  |  [optional] |
|**usernameLength** | **Long** |  |  [optional] |
|**usernamePolicy** | **String** |  |  [optional] |
|**usernameTemplate** | **String** |  |  [optional] |
|**venafiAllowSubdomains** | **Boolean** |  |  [optional] |
|**venafiAllowedDomains** | **List&lt;String&gt;** |  |  [optional] |
|**venafiApiKey** | **String** |  |  [optional] |
|**venafiAutoGeneratedFolder** | **String** |  |  [optional] |
|**venafiBaseUrl** | **String** |  |  [optional] |
|**venafiRootFirstInChain** | **Boolean** |  |  [optional] |
|**venafiSignUsingAkeylessPki** | **Boolean** |  |  [optional] |
|**venafiSignerKeyName** | **String** |  |  [optional] |
|**venafiStorePrivateKey** | **Boolean** |  |  [optional] |
|**venafiTppAccessToken** | **String** |  |  [optional] |
|**venafiTppClientId** | **String** |  |  [optional] |
|**venafiTppPassword** | **String** | Deprecated: VenafiAccessToken and VenafiRefreshToken should be used instead |  [optional] |
|**venafiTppRefreshToken** | **String** |  |  [optional] |
|**venafiTppUsername** | **String** | Deprecated: VenafiAccessToken and VenafiRefreshToken should be used instead |  [optional] |
|**venafiUseTpp** | **Boolean** |  |  [optional] |
|**venafiZone** | **String** |  |  [optional] |
|**warnBeforeUserExpirationMin** | **Long** |  |  [optional] |



