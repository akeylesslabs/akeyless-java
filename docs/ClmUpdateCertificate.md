

# ClmUpdateCertificate

clmUpdateCertificate updates a certificate item (value mode) or the certificate of a classic key (classic-key mode, selected by --signer-key-name). It is a clm-only copy of the legacy update-certificate-value and update-classic-key-certificate commands (L-11). The differences are --new-name (applied after the update) and the refusal of file paths over REST (S-14).

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**addTag** | **List&lt;String&gt;** | List of the new tags that will be attached to this item |  [optional] |
|**certFileData** | **String** | PEM Certificate in a Base64 format (classic-key mode) |  [optional] |
|**certificateFormat** | **String** |  |  [optional] |
|**deleteProtection** | **String** | Protection from accidental deletion of this object [true/false] |  [optional] |
|**description** | **String** | Description of the object |  [optional] |
|**expirationEventIn** | **List&lt;String&gt;** | How many days before the expiration of the certificate would you like to be notified. |  [optional] |
|**format** | **String** | CertificateFormat of the certificate and private key, possible values: cer,crt,pem,pfx,p12. |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**keepPrevVersion** | **String** | Whether to keep previous version [true/false]. If not set, use default according to account settings |  [optional] |
|**key** | **String** | The name of a key to use to encrypt the certificate&#39;s key (if empty, the account default protectionKey key will be used) |  [optional] |
|**keyData** | **String** | Content of the certificate&#39;s private key in a Base64 format. |  [optional] |
|**metadata** | **String** | Deprecated - use description |  [optional] |
|**name** | **String** | Certificate name (value mode) |  [optional] |
|**newName** | **String** | The new certificate name |  [optional] |
|**rmTag** | **List&lt;String&gt;** | List of the existent tags that will be removed from this item |  [optional] |
|**signerKeyName** | **String** | The name of the classic key whose certificate is updated (classic-key mode) |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**value** | **String** | Content of the certificate in a Base64 format. |  [optional] |



