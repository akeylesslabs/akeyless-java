

# ClmCreateIntermediateCAIssuer

clmCreateIntermediateCAIssuer creates an intermediate CA key and issuer under an existing parent issuer. It is a clm-only copy of the legacy generate-intermediate-ca command (L-11): the derived item names, the signing, the SCEP RA flow and the cleanup on failure are the same. Where the legacy command has an implicit value, that value is used when the flag is not given.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**alg** | **String** | The algorithm to use for generating the new key |  [optional] |
|**certDataBase64** | **String** | The CA certificate to import (PEM), base64 encoded |  [optional] |
|**_import** | **Boolean** | Import a key and a certificate instead of generating them |  [optional] |
|**keyDataBase64** | **String** | The RSA private key to import (PEM or OpenSSH), base64 encoded |  [optional] |
|**keyType** | **String** | The type of the key to generate (dfc/classic-key) |  [optional] |
|**protectionKeyName** | **String** | The name of a key that is used to encrypt the secret values of a generated classic key |  [optional] |
|**splitLevel** | **Long** | The number of fragments that the DFC key will be split into |  [optional] |
|**allowAnyName** | **Boolean** | If set, clients can request certificates for any CN |  [optional] |
|**allowCopyExtFromCsr** | **Boolean** | If set, will allow copying the extra extensions from the csr file (if given) |  [optional] |
|**allowSubdomains** | **Boolean** | If set, clients can request certificates for subdomains of the allowed domains |  [optional] |
|**allowedDomains** | **String** | A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list) |  [optional] |
|**allowedExtraExtensions** | **String** | A json string containing the allowed extra extensions for the pki cert issuer |  [optional] |
|**allowedIpSans** | **String** | A list of the allowed CIDRs for ips that clients can request to be included in the certificate as part of the IP Subject Alternative Names (in a comma-delimited list) |  [optional] |
|**allowedUriSans** | **String** | A list of the allowed URIs that clients can request to be included in the certificate as part of the URI Subject Alternative Names (in a comma-delimited list) |  [optional] |
|**autoRenew** | **Boolean** | Automatically renew certificates before expiration |  [optional] |
|**basicConstraints** | **String** | Defines the X.509 Basic Constraints extension for certificates issued by this PKI issuer template |  [optional] |
|**clientFlag** | **Boolean** | If set, certificates will be flagged for client auth use |  [optional] |
|**codeSigningFlag** | **Boolean** | If set, certificates will be flagged for code signing use |  [optional] |
|**country** | **String** | A comma-separated list of countries that will be set in the issued certificate |  [optional] |
|**createPrivateCrl** | **Boolean** | Set this to allow the issuer will expose a CRL endpoint in the Gateway |  [optional] |
|**createPrivateOcsp** | **Boolean** | Set this to enable an OCSP endpoint in the Gateway and include its URL in AIA |  [optional] |
|**createPublicCrl** | **Boolean** | Set this to allow the cert issuer will expose a public CRL endpoint |  [optional] |
|**createPublicOcsp** | **Boolean** | Set this to enable a public OCSP endpoint and include its URL in AIA (served by UAM and includes account id) |  [optional] |
|**criticalExtendedKeyUsage** | **String** | Mark the extended key usage as critical [true/false] |  [optional] |
|**criticalKeyUsage** | **String** | Mark key usage as critical [true/false] |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**description** | **String** | Description of the object |  [optional] |
|**destinationPath** | **String** | A path in which to save generated certificates. SCEP-issued certificates are never stored. |  [optional] |
|**disableWildcards** | **Boolean** | If set, generation of wildcard certificates will be disabled. |  [optional] |
|**enableAcme** | **Boolean** | If set, the cert issuer will support the acme protocol |  [optional] |
|**enableScep** | **Boolean** | If set, the cert issuer will support the scep protocol |  [optional] |
|**expirationEventIn** | **List&lt;String&gt;** | How many days before the expiration of the certificate would you like to be notified. |  [optional] |
|**extendedKeyUsage** | **String** | A comma-separated list of extended key usages: server-auth, client-auth, code-signing. It is ORed into --server-flag, --client-flag and --code-signing-flag. |  [optional] |
|**gwClusterUrl** | **String** | The GW cluster URL to issue the certificate from. Required in Public CA mode, to allow CRLs on private CA, or to enable ACME |  [optional] |
|**isCa** | **Boolean** |  |  [optional] |
|**itemCustomFields** | **Map&lt;String, String&gt;** | Additional custom fields to associate with the item |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keyUsage** | **String** | key-usage |  [optional] |
|**locality** | **String** | A comma-separated list of localities that will be set in the issued certificate |  [optional] |
|**maxPathLen** | **Long** | The maximum path length for the generated certificate. -1, means unlimited |  [optional] |
|**metadata** | **String** | Deprecated - use description |  [optional] |
|**notEnforceHostnames** | **Boolean** | If set, any names are allowed for CN and SANs in the certificate and not only a valid host name |  [optional] |
|**notRequireCn** | **Boolean** | If set, clients can request certificates without a CN |  [optional] |
|**ocspTtl** | **String** | OCSP NextUpdate window for OCSP responses (min 10m). Supports s,m,h,d suffix. |  [optional] |
|**organizationUnits** | **String** | A comma-separated list of organizational units (OU) that will be set in the issued certificate |  [optional] |
|**organizations** | **String** | A comma-separated list of organizations (O) that will be set in the issued certificate |  [optional] |
|**postalCode** | **String** | A comma-separated list of postal codes that will be set in the issued certificate |  [optional] |
|**protectCertificates** | **Boolean** | Whether to protect generated certificates from deletion |  [optional] |
|**province** | **String** | A comma-separated list of provinces that will be set in the issued certificate |  [optional] |
|**scepAzureTarget** | **String** | Existing Azure target to associate in dynamic mode |  [optional] |
|**scepChallengeType** | **String** | SCEP challenge type. Supported values: static and dynamic |  [optional] |
|**scepPassword** | **String** | SCEP static challenge password. Request-only; never returned by Describe |  [optional] |
|**scepRaKeyName** | **String** | SCEP RA key name (intune mode only) |  [optional] |
|**scheduledRenew** | **Long** | Number of days before expiration to renew certificates |  [optional] |
|**serverFlag** | **Boolean** | If set, certificates will be flagged for server auth use |  [optional] |
|**signerKeyName** | **String** | A key to sign the certificate with, required in Private CA mode |  [optional] |
|**splitCertificateChain** | **Boolean** | If set, separates the leaf certificate from the certificate chain. |  [optional] |
|**streetAddress** | **String** | A comma-separated list of street addresses that will be set in the issued certificate |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**ttl** | **String** | The maximum requested Time To Live for issued certificates, in seconds. In case of Public CA, this is based on the CA target&#39;s supported maximum TTLs. Not supported for Let&#39;s Encrypt, which always uses the CA default lifetime (about 90 days). |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**commonName** | **String** | Optional Common Name for the intermediate CA certificate |  [optional] |
|**name** | **String** | Base path for derived intermediate CA resources |  |
|**parentCaIssuer** | **String** | Parent PKI certificate issuer name |  [optional] |
|**tag** | **List&lt;String&gt;** | List of the tags attached to the issuer |  [optional] |



