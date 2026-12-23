

# CertificateInfo


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**extKeyUsage** | **List&lt;Long&gt;** |  |  [optional] |
|**keyUsage** | **Long** | KeyUsage represents the set of actions that are valid for a given key. It&#39;s a bitmap of the KeyUsage* constants. |  [optional] |
|**certificatePem** | **String** | CertificatePem is the certificate itself as PEM. It is kept only for certificates imported from a pfx/p12 file, whose stored value is the password-protected file: the PEM is what lets such an item be re-encoded to pfx/jks or provisioned later, without the file&#39;s password. Empty otherwise. |  [optional] |
|**crlDistributionPoints** | **List&lt;String&gt;** |  |  [optional] |
|**dnsNames** | **List&lt;String&gt;** |  |  [optional] |
|**emailAddresses** | **List&lt;String&gt;** |  |  [optional] |
|**extensions** | [**List&lt;Extension&gt;**](Extension.md) |  |  [optional] |
|**ipAddresses** | **List&lt;String&gt;** |  |  [optional] |
|**isCa** | **Boolean** |  |  [optional] |
|**issuer** | [**Name**](Name.md) |  |  [optional] |
|**issuingCertificateUrl** | **List&lt;String&gt;** |  |  [optional] |
|**keySize** | **Long** |  |  [optional] |
|**notAfter** | **OffsetDateTime** |  |  [optional] |
|**notBefore** | **OffsetDateTime** |  |  [optional] |
|**ocspServer** | **List&lt;String&gt;** |  |  [optional] |
|**publicKeyAlgorithmName** | **String** |  |  [optional] |
|**serialNumber** | **String** |  |  [optional] |
|**sha1Fingerprint** | **String** |  |  [optional] |
|**sha256Fingerprint** | **String** |  |  [optional] |
|**signature** | **String** |  |  [optional] |
|**signatureAlgorithmName** | **String** |  |  [optional] |
|**subject** | [**Name**](Name.md) |  |  [optional] |
|**subjectPublicKey** | **String** |  |  [optional] |
|**uris** | **List&lt;String&gt;** |  |  [optional] |
|**version** | **Long** |  |  [optional] |



