

# ClmCreateCertificate

clmCreateCertificate issues a certificate from a PKI issuer. It is a clm-only copy of the legacy get-pki-certificate command (output mode files) and of get-kube-exec-creds (output mode kube-exec-creds), including that command's cache (L-11). The differences are the PRD flags and the 0600 / 0700 mode of the kube cache (S-16).

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**allowCopyExtFromCsr** | **Boolean** | Copy the extensions of the CSR into the certificate |  [optional] |
|**altNames** | **String** | The Subject Alternative Names to be included in the PKI certificate (in a comma-separated list) |  [optional] |
|**apiVersion** | **String** | Client authentication API version, in kube-exec-creds output mode |  [optional] |
|**basicConstraints** | **String** | The Basic Constraints of the requested certificate: CA:true is the same as --is-ca |  [optional] |
|**commonName** | **String** | The common name to be included in the PKI certificate (if CSR is supplied this flag is ignored and the CSR subject CN is taken) |  [optional] |
|**criticalExtendedKeyUsage** | **String** | Mark the extended key usage of the certificate as critical [true/false] |  [optional] |
|**criticalKeyUsage** | **String** | Mark the key usage of the certificate as critical [true/false] |  [optional] |
|**csrDataBase64** | **String** | Certificate Signing Request contents encoded in base64 to generate the certificate with |  [optional] |
|**destinationPath** | **String** | The path to save the certificate in, instead of the issuer&#39;s destination path |  [optional] |
|**expirationEventIn** | **List&lt;String&gt;** | How many days before the expiration of the certificate would you like to be notified. |  [optional] |
|**extendedKeyUsage** | **String** | A comma-separated list of extended key usage requests (server-auth, client-auth, code-signing, email-protection, time-stamping, ocsp-signing, any) |  [optional] |
|**extraExtensions** | **String** | A json string that defines the requested extra extensions for the certificate |  [optional] |
|**isCa** | **Boolean** | Request a CA certificate (the existing subordinate_ca request) |  [optional] |
|**issuerName** | **String** | The name of the PKI certificate issuer |  |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keyDataBase64** | **String** | PKI key file contents. If this option is used, the certificate will be printed to stdout |  [optional] |
|**keyUsage** | **String** | A comma-separated list of key usage requests (digital-signature, non-repudiation, key-encipherment, data-encipherment, key-agreement, cert-sign, crl-sign, encipher-only, decipher-only) |  [optional] |
|**maxPathLen** | **Long** | The maximum path length for the generated certificate. -1, means unlimited unless the signing certificate has a maximum path length set |  [optional] |
|**outputMode** | **String** | The output: files (the certificate) or kube-exec-creds (an ExecCredential for kubectl, not available over the Gateway REST API) |  [optional] |
|**signerKeyName** | **String** | The classic key to sign with, in classic-key signing mode |  [optional] |
|**signerKeyVersion** | **Integer** | The version of the classic key, in classic-key signing mode |  [optional] |
|**signingMode** | **String** | The signing mode: issuer (sign with the PKI issuer) or classic-key (sign with a classic key) |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**ttl** | **String** | Updated certificate lifetime in seconds (must be less than the Certificate Issuer default TTL). Ignored for Let&#39;s Encrypt public CA issuers, which always use the CA default lifetime (about 90 days). |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**unconstrained** | **Boolean** | Do not check the certificate against the policy of the issuer, in classic-key signing mode |  [optional] |
|**uriSans** | **String** | The URI Subject Alternative Names to be included in the PKI certificate (in a comma-separated list) |  [optional] |



