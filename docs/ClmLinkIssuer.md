

# ClmLinkIssuer

clmLinkIssuer links a child issuer under a parent issuer. With --re-sign (the default) the parent signs a new CA certificate for the child's existing signer key first; the key never leaves the key service. The link itself is made by the server (link-pki-cert-issuer).

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**child** | **String** | The issuer that becomes the child |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**parent** | **String** | The issuer that becomes the parent |  [optional] |
|**reSign** | **Boolean** | Re-sign the child&#39;s CA certificate with the parent |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



