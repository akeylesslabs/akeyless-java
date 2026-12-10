

# GenericACMETargetDetails


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountKeyPem** | **String** | ACME Account Private Key (PEM-encoded) Generated and stored by the gateway on first certificate issuance Stored encrypted, required for certificate operations and revocation |  [optional] |
|**accountUrl** | **String** | ACME Account URL (returned after registration with the ACME server) Used to retrieve existing account instead of re-registering |  [optional] |
|**acmeUrl** | **String** | ACME directory URL (https only) Required, cannot be updated |  [optional] |
|**caCertificate** | **String** | PEM CA certificate(s) used to verify the ACME server. When set, it replaces the system trust store Optional |  [optional] |
|**challengeType** | **String** | ACMEChallengeType defines ACME challenge type for Let&#39;s Encrypt |  [optional] |
|**dnsPropagationWait** | **Long** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. |  [optional] |
|**dnsResolvers** | **List&lt;String&gt;** | Custom recursive DNS resolvers (ip:port) for propagation checks. |  [optional] |
|**dnsSkipPrecheck** | **Boolean** | Skip authoritative nameserver propagation pre-check. |  [optional] |
|**dnsTargetName** | **String** | Name of DNS target (transient field - not stored in DB) Used by CLI to pass DNS target name to SDK for creating target_object_assoc Retrieved from target_object_assoc when reading target Required when ChallengeType is \&quot;dns\&quot; |  [optional] |
|**dnsTargetType** | **String** |  |  [optional] |
|**dnsTimeout** | **Long** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. |  [optional] |
|**dnsZone** | **String** | Cloudflare zone identifier Required when DNSTargetType is Cloudflare |  [optional] |
|**eabHmacKey** | **String** | External Account Binding HMAC key (base64url) Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account |  [optional] |
|**eabKeyId** | **String** | External Account Binding key identifier Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account |  [optional] |
|**email** | **String** | Email address for ACME account registration Required |  [optional] |
|**expectedAccount** | **String** | Request-only, never stored: the account fingerprint that these details were read with, set by a client that saves them whole from an earlier copy (the Console, through the Gateway). The SDK sends it to UAM as the ACMETargetExpectedAccountAttr attribute and removes it before the details are encrypted. Nil when the client did not read the details first; empty means no account was stored. |  [optional] |
|**gcpProject** | **String** | GCP Cloud DNS: Project ID Optional - can be derived from service account |  [optional] |
|**hostedZone** | **String** | AWS Route53: Hosted zone ID Required when DNSTargetType is AWS |  [optional] |
|**resourceGroup** | **String** | Azure DNS: Resource group name Required when DNSTargetType is Azure |  [optional] |



