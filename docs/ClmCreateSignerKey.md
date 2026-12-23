

# ClmCreateSignerKey

The differences from the legacy commands are the fixes of the design: the file paths are refused over REST (S-14), the expiration events are validated for every key type, and the flags that do not fit the chosen mode are errors.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**alg** | **String** | Key algorithm. dfc and --import: [AES128GCM, AES256GCM, AES128SIV, AES256SIV, AES128CBC, AES256CBC, RSA1024, RSA2048, RSA3072, RSA4096] (--import: RSA only); classic-key: [AES128GCM, AES256GCM, AES128SIV, AES256SIV, RSA1024, RSA2048, RSA3072, RSA4096, EC256, EC384, GPG, MLDSA44, MLDSA65, MLDSA87, MLKEM768, MLKEM1024, MLKEM768X25519] |  [optional] |
|**autoRotate** | **String** | Whether to automatically rotate every rotation_interval days, or disable existing automatic rotation [true/false] |  [optional] |
|**certDataBase64** | **String** | Certificate in PEM format, base64 encoded. classic-key and --import only |  [optional] |
|**certificateCommonName** | **String** | Common name for the generated certificate. Relevant only for --self-signed. |  [optional] |
|**certificateCountry** | **String** | Country name for the generated certificate. Relevant only for --self-signed. |  [optional] |
|**certificateDigestAlgo** | **String** | Digest algorithm to be used for the certificate key signing. |  [optional] |
|**certificateFormat** | **String** |  |  [optional] |
|**certificateLocality** | **String** | Locality for the generated certificate. Relevant only for --self-signed. |  [optional] |
|**certificateOrganization** | **String** | Organization name for the generated certificate. Relevant only for --self-signed. |  [optional] |
|**certificateProvince** | **String** | Province name for the generated certificate. Relevant only for --self-signed. |  [optional] |
|**certificateTtl** | **Long** | TTL in days for the generated certificate. Required only for --self-signed. |  [optional] |
|**confFileData** | **String** | The csr config data in base64 encoding |  [optional] |
|**customerFrgId** | **String** | The customer fragment ID that will be used to create the key. dfc and --import only |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**description** | **String** | Description of the object |  [optional] |
|**expirationEventIn** | **List&lt;String&gt;** | How many days before the expiration of the certificate would you like to be notified. |  [optional] |
|**gpgAlg** | **String** | Classic key only: the gpg algorithm when the key type is GPG |  [optional] |
|**hashAlgorithm** | **String** | Specifies the hash algorithm used for the key&#39;s operations, available options: [SHA256, SHA384, SHA512] |  [optional] |
|**_import** | **Boolean** | Upload an existing RSA private key as a DFC key instead of generating a key |  [optional] |
|**itemCustomFields** | **Map&lt;String, String&gt;** | Additional custom fields to associate with the item |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keyDataBase64** | **String** | The private key to import in Base64 format |  [optional] |
|**keyType** | **String** |  |  [optional] |
|**metadata** | **String** | Deprecated - use description |  [optional] |
|**name** | **String** | Signer key name |  |
|**overwrite** | **String** | Overwrite an existing key. --import only |  [optional] |
|**protectionKeyName** | **String** | The name of a key that is used to encrypt the classic key value (if empty, the account default key is used). classic-key only |  [optional] |
|**rotationEventIn** | **List&lt;String&gt;** | How many days before the rotation of the item would you like to be notified |  [optional] |
|**rotationInterval** | **String** | The number of days to wait between every automatic rotation (dfc: 7-365, classic-key: 1-365) |  [optional] |
|**selfSigned** | **Boolean** | Whether to generate a self signed certificate with the key. If set, --certificate-ttl must be provided. |  [optional] |
|**splitLevel** | **Long** | The number of fragments that the item will be split into (not includes customer fragment). dfc and --import only |  [optional] |
|**tag** | **List&lt;String&gt;** | List of the tags attached to this key |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



