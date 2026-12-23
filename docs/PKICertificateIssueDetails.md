

# PKICertificateIssueDetails


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**acmeEnabled** | **Boolean** |  |  [optional] |
|**additionalExtKeyUsages** | **List&lt;String&gt;** | AdditionalExtKeyUsages are the permitted extended key usages that have no flag of their own (emailprotection, timestamping, ocspsigning, any). nil: not given (a legacy full-replace update keeps the stored list); a non-nil empty list clears it. |  [optional] |
|**allowAnyName** | **Boolean** |  |  [optional] |
|**allowCopyExtFromCsr** | **Boolean** |  |  [optional] |
|**allowSubdomains** | **Boolean** |  |  [optional] |
|**allowedDomainsList** | **List&lt;String&gt;** |  |  [optional] |
|**allowedExtraExtensions** | **Map&lt;String, List&lt;String&gt;&gt;** |  |  [optional] |
|**allowedIpSans** | **List&lt;String&gt;** |  |  [optional] |
|**allowedUriSans** | **List&lt;String&gt;** |  |  [optional] |
|**autoRenewCertificate** | **Boolean** |  |  [optional] |
|**basicConstraints** | **String** |  |  [optional] |
|**basicConstraintsCritical** | **Boolean** |  |  [optional] |
|**basicConstraintsValidForNonCa** | **Boolean** |  |  [optional] |
|**certificateAuthorityMode** | **String** |  |  [optional] |
|**clientFlag** | **Boolean** |  |  [optional] |
|**codeSigningFlag** | **Boolean** |  |  [optional] |
|**country** | **List&lt;String&gt;** |  |  [optional] |
|**createPrivateCrl** | **Boolean** |  |  [optional] |
|**createPrivateOcsp** | **Boolean** | CreatePrivateOcsp enables exposing an OCSP endpoint on the Gateway and embedding its URL in the AIA extension of issued certificates. |  [optional] |
|**createPublicCrl** | **Boolean** |  |  [optional] |
|**createPublicOcsp** | **Boolean** | CreatePublicOcsp enables exposing a public OCSP endpoint on the Gateway and embedding its URL in the AIA extension of issued certificates. |  [optional] |
|**criticalExtKeyUsage** | **Boolean** | CriticalExtKeyUsage marks the extended key usage of issued certificates critical when the request did not say so. nil: not set. |  [optional] |
|**destinationPath** | **String** | DestinationPath is the destination to save generated certificates |  [optional] |
|**disableWildcards** | **Boolean** |  |  [optional] |
|**enforceHostnames** | **Boolean** |  |  [optional] |
|**expirationEvents** | [**List&lt;CertificateExpirationEvent&gt;**](CertificateExpirationEvent.md) | ExpirationNotification holds a list of expiration notices that should be sent in case a certificate is about to expire, this value is being propagated to the Certificate resources that are created |  [optional] |
|**gwClusterId** | **Long** |  |  [optional] |
|**gwClusterUrl** | **String** | GWClusterURL is required when CAMode is \&quot;public\&quot; and it defines the cluster URL the PKI should be issued from. The GW cluster must have permissions to read associated target&#39;s details |  [optional] |
|**isCa** | **Boolean** |  |  [optional] |
|**keyBits** | **Long** |  |  [optional] |
|**keyType** | **String** |  |  [optional] |
|**keyUsageList** | **List&lt;String&gt;** |  |  [optional] |
|**locality** | **List&lt;String&gt;** |  |  [optional] |
|**maxPathLen** | **Long** |  |  [optional] |
|**nonCriticalKeyUsage** | **Boolean** |  |  [optional] |
|**notBeforeDuration** | **Long** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. |  [optional] |
|**ocspNextUpdate** | **Long** | OcspNextUpdate defines the desired NextUpdate window for OCSP responses. Value is in seconds; 0 means not set. Minimum enforced is 10 minutes. |  [optional] |
|**organizationList** | **List&lt;String&gt;** |  |  [optional] |
|**organizationUnitList** | **List&lt;String&gt;** |  |  [optional] |
|**parentIssuerItemId** | **Long** | ParentIssuerItemID is the item id of the PKI issuer that signed this issuer&#39;s CA certificate; the link-pki-cert-issuer operation sets it. |  [optional] |
|**pkiIssuerType** | **String** |  |  [optional] |
|**postalCode** | **List&lt;String&gt;** |  |  [optional] |
|**protectGeneratedCertificates** | **Boolean** | ProtectGeneratedCertificates dictates whether the created certificates should be protected from deletion |  [optional] |
|**province** | **List&lt;String&gt;** |  |  [optional] |
|**renewBeforeExpirationInDays** | **Long** |  |  [optional] |
|**requireCn** | **Boolean** |  |  [optional] |
|**scepChallengeMode** | **String** | ScepChallengeMode is the SCEP challenge mode. Stage 1 supports only \&quot;static\&quot;. |  [optional] |
|**scepEnabled** | **Boolean** | ScepEnabled turns on SCEP enrollment for this dedicated PKI issuer. |  [optional] |
|**serverFlag** | **Boolean** |  |  [optional] |
|**splitCertificateChain** | **Boolean** | SplitCertificateChain, when enabled, separates the leaf certificate from the certificate chain. |  [optional] |
|**streetAddress** | **List&lt;String&gt;** |  |  [optional] |



