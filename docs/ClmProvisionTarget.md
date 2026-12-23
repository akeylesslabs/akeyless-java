

# ClmProvisionTarget

The differences from the legacy commands are the fixes of the design: --certificate-name names the certificate item (the legacy cloud object name is --cloud-certificate-name), --type is checked against the target, and the flags that do not fit the chosen mode are errors.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**assocId** | **String** | The association id to be deleted (relevant only with --unlink) |  [optional] |
|**bindSslProfiles** | **List&lt;String&gt;** | Bind the provisioned certificate to an existing client-ssl/server-ssl profile (F5 BIG-IP) |  [optional] |
|**certificateArn** | **String** | The ARN of an existing imported ACM certificate to re-import into |  [optional] |
|**certificateFormat** | **String** | The format the certificate will be provisioned with, available options: pem,pfx,jks |  [optional] |
|**certificateName** | **String** | The certificate to provision (the same as --name) |  [optional] |
|**certificatePath** | **String** | A path on the target to store the certificate pem file |  [optional] |
|**chainPath** | **String** | A path on the target to store the full chain pem file |  [optional] |
|**cloudCertificateName** | **String** | The name of the certificate object in the cloud provider |  [optional] |
|**displayId** | **String** | Certificate display ID (relevant only with --reprovision) |  [optional] |
|**f5SaveConfig** | **Boolean** | Save the F5 running configuration after each successful provisioning |  [optional] |
|**f5SyncDeviceGroup** | **String** | Sync the F5 configuration to this device group after each successful provisioning |  [optional] |
|**iisBindingHostname** | **String** | The optional host name of the IIS binding |  [optional] |
|**iisBindingIpAddress** | **String** | Comma-separated IP addresses of the IIS bindings |  [optional] |
|**iisBindingPort** | **Long** | The port of the IIS binding, 443 when omitted |  [optional] |
|**iisCreateBinding** | **Boolean** | Create the IIS https binding if the website has none matching |  [optional] |
|**iisRestartWebsite** | **Boolean** | Restart the IIS website after the certificate is bound |  [optional] |
|**iisWebsiteName** | **String** | The IIS website to bind the provisioned certificate to |  [optional] |
|**itemId** | **Long** | Certificate item ID (relevant only with --reprovision) |  [optional] |
|**jksPassword** | **String** | JKS file password; required when certificate-format is jks |  [optional] |
|**json** | **Boolean** | Set output format to JSON |  [optional] |
|**k8sNamespace** | **String** |  |  [optional] |
|**k8sSecretName** | **String** | The name of the Kubernetes Secret (kubernetes.io/tls) to write, for a k8s target (--type k8s-secret) |  [optional] |
|**keyAlias** | **String** | Alias the entry is stored under in the JKS file, default certificate (max 128 characters) |  [optional] |
|**keyVault** | **String** | The Azure Key Vault name to provision the certificate to |  [optional] |
|**locationScope** | **String** | The GCP Certificate Manager location |  [optional] |
|**name** | **String** | The certificate to provision (the same as --certificate-name) |  [optional] |
|**pfxPassword** | **String** | PFX file password; required when certificate-format is pfx |  [optional] |
|**postProvisionCommand** | **String** | A custom command to run on the remote target after successful provisioning |  [optional] |
|**privateKeyPath** | **String** | A path on the target to store the private key |  [optional] |
|**projectId** | **String** | Project id of the GCP KMS (copied from associate-target; certificate provisioning does not use it) |  [optional] |
|**provisioningScheduleDays** | **String** | Comma-separated UTC weekdays on which the certificate is provisioned after a renewal |  [optional] |
|**provisioningScheduleTime** | **String** | The UTC time of day, as HH:MM, at which the certificate is provisioned |  [optional] |
|**purpose** | **String** | Purpose of the key in GCP KMS (copied from associate-target; certificate provisioning does not use it) |  [optional] |
|**reprovision** | **Boolean** | Provision a certificate that is already associated again, instead of linking it |  [optional] |
|**targetName** | **String** | The target to provision to |  [optional] |
|**token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) |  [optional] |
|**type** | **String** | The type of the target, checked against the target: ssh, windows, aws, gcp, azure, f5 |  [optional] |
|**uidToken** | **String** | The universal identity token, Required only for universal_identity authentication |  [optional] |
|**unlink** | **Boolean** | Delete the association between the certificate and the target instead of linking it |  [optional] |
|**webhookHeaders** | **String** | The headers of the webhook request |  [optional] |
|**webhookUrl** | **String** | The URL to POST the certificate material to, for --type generic-webhook |  [optional] |



