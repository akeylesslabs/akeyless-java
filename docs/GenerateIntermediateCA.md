

# GenerateIntermediateCA

GenerateIntermediateCA provisions an intermediate CA under an eligible parent. [Deprecated: Use clm create intermediate-ca-issuer command]

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**alg** | **String** |  |  [optional] |
|**allowedDomains** | **String** | Allowed domains for future leaf issuance, not inherited into the SCEP subordinate CA certificate |  [optional] |
|**commonName** | **String** | Optional Common Name for the intermediate CA certificate |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**destinationPath** | **String** | Optional destination path, used only when SCEP is provisioned, for certificates issued by the new issuer through regular PKI issuance. SCEP-issued certificates are never stored. Not derived from the CA certificate item path. |  [optional] |
|**enableScep** | **Boolean** | Enable SCEP issuance for static or dynamic challenge type |  [optional] |
|**extendedKeyUsage** | **String** | Extended key usage for future leaf issuance (serverauth / clientauth / codesigning) |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**maxPathLen** | **Long** | The maximum path length of the generated intermediate CA certificate |  [optional] |
|**name** | **String** | Base path for derived intermediate CA resources |  |
|**parentCaName** | **String** | Parent PKI certificate issuer name |  [optional] |
|**scepAzureTarget** | **String** | Existing Azure target to associate for dynamic SCEP mode |  [optional] |
|**scepChallengeType** | **String** | SCEP challenge type. Supported values: static and dynamic |  [optional] |
|**scepPassword** | **String** | SCEP static challenge password. Request-only; never returned. Not allowed for intune. |  [optional] |
|**splitLevel** | **Long** | The number of fragments that the DFC key will be split into |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**ttl** | **String** | Maximum TTL for certificates issued by the new intermediate issuer, supported formats are s,m,h,d |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



