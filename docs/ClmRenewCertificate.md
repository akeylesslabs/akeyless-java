

# ClmRenewCertificate

clmRenewCertificate renews a PKI certificate. It is a clm-only copy of the legacy renew-certificate command (L-11), including the provisioning-aware path.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**generateKey** | **Boolean** | Generate a new key as part of the certificate renewal |  [optional] |
|**issuerName** | **String** | The name of the PKI certificate issuer |  [optional] |
|**itemId** | **Long** | Certificate item id |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**name** | **String** | Certificate name |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**ttl** | **String** | The lifetime of the renewed certificate |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



