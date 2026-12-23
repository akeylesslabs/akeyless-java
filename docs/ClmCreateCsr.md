

# ClmCreateCsr

The differences are the PRD flag names (the legacy spellings are accepted as aliases), the key usage translation (S-4).

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**alg** | **String** |  |  [optional] |
|**altNames** | **String** | A comma-separated list of dns alternative names |  [optional] |
|**certificateType** | **String** | A comma-separated list of certificate types to include in the CSR certificate (ssl-client/ssl-server/certificate-signing) |  [optional] |
|**commonName** | **String** | The common name to be included in the CSR certificate |  |
|**country** | **String** | The country to be included in the CSR certificate |  [optional] |
|**critical** | **Boolean** | Add critical to the key usage extension (will be false if not added) |  [optional] |
|**customerFrgId** | **String** | The customer fragment ID that will be used to create the key (if empty, the key will be created independently of a customer fragment) |  [optional] |
|**emailAddresses** | **String** | A comma-separated list of email addresses alternative names |  [optional] |
|**exportPrivateKey** | **Boolean** | The flag to indicate if the private key should be exported |  [optional] |
|**extendedKeyUsage** | **String** | A comma-separated list of extended key usages to include in the CSR certificate |  [optional] |
|**generateKey** | **Boolean** | Generate a new key for the csr. Omitted: a key is generated when --alg is given |  [optional] |
|**hashAlgorithm** | **String** | Specifies the hash algorithm used for the encryption key&#39;s operations, available options: SHA256, SHA384, SHA512 |  [optional] |
|**ipAddresses** | **String** | A comma-separated list of ip addresses alternative names |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keyType** | **String** | The type of the key to generate (classic-key/dfc) |  |
|**keyUsage** | **String** | A comma-separated list of key usages to include in the CSR certificate |  [optional] |
|**locality** | **String** | The locality (city) to be included in the CSR certificate |  [optional] |
|**name** | **String** | The key name |  |
|**organizationUnits** | **String** | The organizational unit (department) to be included in the CSR certificate |  [optional] |
|**organizations** | **String** | The organization to be included in the CSR certificate |  [optional] |
|**province** | **String** | The province (state) to be included in the CSR certificate |  [optional] |
|**splitLevel** | **Long** | The number of fragments that the item will be split into (not includes customer fragment) |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**uriSans** | **String** | A comma-separated list of uri alternative names |  [optional] |



