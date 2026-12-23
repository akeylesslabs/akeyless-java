

# ClmGetIssuer

clmGetIssuer gets the details of a PKI certificate issuer. It is a clm-only copy of the describe path of the legacy describe-item command (L-11) that refuses an item that is not a PKI certificate issuer.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accessibility** | **String** | for personal password manager |  [optional] |
|**bastionDetails** | **Boolean** | Indicate if the issuer should return with ztb cluster details (url, etc) |  [optional] |
|**derCertificateFormat** | **Boolean** | The certificate will be displayed in DER format |  [optional] |
|**displayId** | **String** | The display id of the issuer |  [optional] |
|**gatewayDetails** | **Boolean** | Indicate if the issuer should return with clusters details (url, etc) |  [optional] |
|**includeChain** | **Boolean** | Add the certificate chain of the issuer (its parent issuers) to the output |  [optional] |
|**itemCustomFieldsDetails** | **Boolean** | Include all item custom fields details |  [optional] |
|**itemId** | **Long** | Item id of the issuer |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**name** | **String** | Issuer name |  [optional] |
|**outputFormat** | **String** | The format of the issuer certificate: pem or der |  [optional] |
|**servicesDetails** | **Boolean** | Include all associated services details |  [optional] |
|**showEndpoints** | **Boolean** | Print the CRL, OCSP and ACME directory URLs of the issuer |  [optional] |
|**showVersions** | **Boolean** | Include all issuer versions in reply |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



