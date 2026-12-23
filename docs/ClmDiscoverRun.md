

# ClmDiscoverRun

clmDiscoverRun starts a certificate discovery. It is a clm-only copy of the legacy certificate-discovery command (L-11) with the PRD flag names (--targets, --ports, destination-path) next to the legacy ones.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**debug** | **Boolean** | Debug mode |  [optional] |
|**destinationPath** | **String** | The folder where the results will be saved |  [optional] |
|**excludeHosts** | **String** | A comma separated list of IP addresses, CIDR ranges, or DNS names to exclude from the scan |  [optional] |
|**expirationEventIn** | **List&lt;String&gt;** | How many days before the expiration of the certificate would you like to be notified. |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**ports** | **String** | A comma separated list of port ranges Examples: \&quot;80,443\&quot; or \&quot;80,443,8080-8090\&quot; or \&quot;443\&quot; |  [optional] |
|**protectionKey** | **String** | The name of the key that protects the certificate value |  [optional] |
|**scope** | **String** | The kind of the targets: cidr, ip-range or dns-list. When empty, any mix of IPs, CIDRs and DNS names is accepted |  [optional] |
|**tag** | **List&lt;String&gt;** | Tags added to every certificate saved by the discovery |  [optional] |
|**targets** | **String** | A comma separated list of IPs, CIDR ranges, or DNS names to discover |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |



