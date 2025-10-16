## 1. Deploy Acmebot

### Use Azure Portal (ARM Template)

| Azure (Public) | Azure China | Azure Government |
| :---: | :---: | :---: |
| <a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fshibayan%2Fkeyvault-acmebot%2Fmaster%2Fazuredeploy.json" target="_blank"><img src="https://aka.ms/deploytoazurebutton" /></a> | <a href="https://portal.azure.cn/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fshibayan%2Fkeyvault-acmebot%2Fmaster%2Fazuredeploy.json" target="_blank"><img src="https://aka.ms/deploytoazurebutton" /></a> | <a href="https://portal.azure.us/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fshibayan%2Fkeyvault-acmebot%2Fmaster%2Fazuredeploy.json" target="_blank"><img src="https://aka.ms/deploytoazurebutton" /></a> |

### Use Terraform Module

Learn more at https://registry.terraform.io/modules/shibayan/keyvault-acmebot/azurerm/latest

### Use Bicep Module

Learn more at https://github.com/shibayan/keyvault-acmebot/issues/427

## 2. Select the ACME CA you want to use

Acmebot allows you to select the ACME CA that will issue the certificate in the configuration. Currently, the following CAs have been verified to work.

- [Let's Encrypt](https://letsencrypt.org/)
  - `https://acme-v02.api.letsencrypt.org/directory`
- [Buypass Go SSL](https://www.buypass.com/ssl/resources/acme-free-ssl)
  - `https://api.buypass.com/acme/directory`
- [ZeroSSL](https://zerossl.com/features/acme/) (Requires EAB Credentials)
  - `https://acme.zerossl.com/v2/DV90/`
- [Google Trust Services](https://pki.goog/) (Requires EAB Credentials)
  - `https://dv.acme-v02.api.pki.goog/directory`
- [SSL.com](https://www.ssl.com/how-to/order-free-90-day-ssl-tls-certificates-with-acme/) (Requires EAB Credentials)
  - For RSA: `https://acme.ssl.com/sslcom-dv-rsa`
  - For ECDSA: `https://acme.ssl.com/sslcom-dv-ecc`
- [Entrust](https://www.entrust.com/) (Requires EAB Credentials)

>[!NOTE]
>Additional configuration is required when using ACME CA where EAB is required. Please refer to the following document for details.
>
>- [External Account Binding](https://github.com/shibayan/keyvault-acmebot/wiki/External-Account-Binding)

## 3. Add application settings

Update the following configuration settings of the Function App:

- `Acmebot:VaultBaseUrl`
  - DNS name of the Azure Key Vault (if you are using an existing Key Vault)
- `Acmebot:Webhook`
  - Webhook destination URL (optional, Slack and Microsoft Teams are recommended)
  - Message will be sent when the process succeeds or fails
- `Acmebot:PreferredChain`
  - Set the CA name of the certificate chain you wish to use (optional)
- `Acmebot:MitigateChainOrder`
  - Set to true, you can avoid incorrect order in the **Application Gateway** (default: `false`)
- `Acmebot:RenewBeforeExpiry`
  - Set the number of days to renew a certificate before it expires (default: 30)
- `Acmebot:UseSystemNameServer`
  - Set to true, Use App Service default DNS for domain validation instead of external DNS (default: `false`)
- `Acmebot:DefaultSigner`
  - Specifies the default algorithm to be used in ACME requests. This option is effectively for Entrust (optional)
- `Acmebot:ManagedIdentityClientId`
  - Specify the client ID explicitly when using User-assigned managed identity (optional)

There are also additional settings that will be automatically created by Key Vault Acmebot:

- `Acmebot:Endpoint`
  - The ACME endpoint used to issue certificates
- `Acmebot:Contacts`
  - The email address (required) used in ACME account registration

## 4. Add settings for your choice DNS provider

For instructions on how to configure each DNS provider, please refer to the following page.

https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Provider-Configuration

### Supported DNS providers

- Amazon Route 53
- Azure DNS
- Cloudflare
- DNS Made Easy
- Gandi LiveDNS
- GoDaddy
- Google Cloud DNS
- TransIP DNS
- Custom DNS Provider

## 5. Enable App Service Authentication

You must enable Authentication on the Function App that is deployed as part of this application.

In the Azure Portal, open the Function blade then select the `Authentication` menu and enable App Service authentication. Click on the `Add identity provider` button to display the screen for adding a new identity provider. If you select `Microsoft` as your Identity provider, the required settings will be automatically filled in for you. The default settings are fine.

![Add an Identity provider](https://user-images.githubusercontent.com/1356444/117532648-79e00300-b023-11eb-8cf1-92a11ffb115a.png)

Make sure that the App Service Authentication setting is set to `Require authentication`. The permissions can basically be left at the default settings.

![App Service Authentication settings](https://user-images.githubusercontent.com/1356444/117532660-8c5a3c80-b023-11eb-8573-df2e418d5c2f.png)

>[!NOTE]
>If you are using Sovereign Cloud, you may not be able to select Express. Enable authentication from the advanced settings with reference to the following document.
>
>- https://docs.microsoft.com/en-us/azure/app-service/configure-authentication-provider-aad#-configure-with-advanced-settings
>
>Finally, you can save your previous settings to enable App Service authentication.

## 6. Add to Key Vault access policies (if you use an existing Key Vault)

Open the access policy of the Key Vault and add the `Certificate management` access policy for the deployed application.

![image](https://user-images.githubusercontent.com/1356444/46597665-19f7e780-cb1c-11e8-9cb3-82e706d5dfd6.png)

## 7. Access to Dashboard

Access `https://YOUR-FUNCTIONS.azurewebsites.net/dashboard` with a browser, you will see a list of certificates managed by Acmebot. From this dashboard, you can easily issue new certificates and renew and revoke existing ones.

![dashboard](https://user-images.githubusercontent.com/1356444/140616620-5e961f22-fdb6-4414-9556-5d4a003cd223.png)

The dashboard feature is currently in preview. If you have any bugs or feature suggestions, please let us know in issue [#341](https://github.com/shibayan/keyvault-acmebot/issues/341).