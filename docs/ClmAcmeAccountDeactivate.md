

# ClmAcmeAccountDeactivate

clmAcmeAccountDeactivate deactivates or deletes an ACME account. It is a clm-only copy of the legacy deactivate-acme-account command (L-11) with the PRD aliases --issuer-name, --account-id and --delete.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountId** | **String** | The acme account id to deactivate |  |
|**delete** | **Boolean** | Delete the account |  [optional] |
|**issuerName** | **String** | The name of the PKI certificate issuer |  |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



