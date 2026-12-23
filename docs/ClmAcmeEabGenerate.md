

# ClmAcmeEabGenerate

clmAcmeEabGenerate generates an external account binding for a cert issuer. It is a clm-only copy of the legacy generate-acme-eab command (L-11) with the PRD alias --issuer-name.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**issuerName** | **String** | The name of the PKI certificate issuer |  |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



