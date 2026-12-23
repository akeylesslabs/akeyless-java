

# GetCertificateValue

getCertificateValue is a command that gets a certificate value. [Deprecated: Use clm get certificate command]

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**certIssuerName** | **String** | The parent PKI Certificate Issuer&#39;s name of the certificate, required when used with display-id and token |  [optional] |
|**displayId** | **String** | Certificate display ID |  [optional] |
|**extractPem** | **Boolean** | If set, a certificate stored as pfx/p12 is returned as a PEM chain and a PEM private key instead of the stored file |  [optional] |
|**format** | **String** | Format to download the certificate in [pem/pfx/jks], jks requires a password, and so does pfx unless the certificate was imported as pfx and --include-private-key is set (then it is downloaded as it is, with its private key) |  [optional] |
|**ignoreCache** | **String** | Retrieve the Secret value without checking the Gateway&#39;s cache [true/false]. This flag is only relevant when using the RestAPI |  [optional] |
|**includePrivateKey** | **Boolean** | If set, includes the private key in the pfx/jks file, only relevant when format is pfx or jks. For a certificate imported as pfx, it also lets format pfx without a password return the stored file as it is |  [optional] |
|**issuanceToken** | **String** | Token for getting the issued certificate |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**leafOnly** | **Boolean** | If set, downloads only the leaf certificate instead of the full chain, only available for certificates issued with split certificate chain enabled |  [optional] |
|**name** | **String** | Certificate name |  [optional] |
|**password** | **String** | Password to protect the pfx/jks file, required when format is jks, and when format is pfx unless the certificate was imported as pfx and --include-private-key is set (then it is downloaded as it is, with its private key) |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**version** | **Integer** | Certificate version |  [optional] |



