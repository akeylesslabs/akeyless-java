

# ClmCreateChainOfTrust

clmCreateChainOfTrust creates a root CA and an intermediate CA issuer under it. It is a clm-only copy of the legacy generate-ca command (L-11): the item names, the keys, the signing and the issuers are the same. The differences are the fixes of the design: no debug lines on stdout, a rollback of the items of this run when a later step fails, and the PRD flags.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**alg** | **String** |  |  [optional] |
|**allowedDomains** | **String** | A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list) |  [optional] |
|**autoRenew** | **Boolean** | Automatically renew certificates of the intermediate issuer before expiration |  [optional] |
|**basicConstraints** | **String** | The X.509 Basic Constraints of the root CA certificate. Format: [critical,]CA:true[,pathlen:N]. pathlen sets --max-path-len |  [optional] |
|**commonNameIntermediate** | **String** |  |  [optional] |
|**commonNameRoot** | **String** |  |  [optional] |
|**createPrivateOcsp** | **Boolean** | Set this to enable an OCSP endpoint in the Gateway for both issuers |  [optional] |
|**createPublicCrl** | **Boolean** | Set this to allow both issuers to expose a public CRL endpoint |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**enableAcme** | **Boolean** | If set, the intermediate issuer will support the acme protocol |  [optional] |
|**expirationEventIn** | **List&lt;String&gt;** | How many days before the expiration of a certificate would you like to be notified (intermediate issuer) |  [optional] |
|**extendedKeyUsage** | **String** | A comma separated list of extended key usage for the intermediate (server-auth / client-auth / code-signing) |  [optional] |
|**gwClusterUrl** | **String** | The GW cluster URL of both issuers. Required to allow CRLs, OCSP, ACME or auto renewal |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keyType** | **String** |  |  [optional] |
|**maxPathLen** | **Long** | The maximum number of intermediate certificates that can appear in a certification path |  [optional] |
|**pkiChainName** | **String** | PKI chain name |  |
|**protectionKeyName** | **String** | The name of a key that used to encrypt the secrets values (if empty, the account default protectionKey key will be used) |  [optional] |
|**splitLevel** | **Long** | The number of fragments that the item will be split into |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**ttlIntermediate** | **String** | The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d |  [optional] |
|**ttlRoot** | **String** |  |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



