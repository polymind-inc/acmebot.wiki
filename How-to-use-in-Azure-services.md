- [App Service (Web Apps / Functions / Containers)](#app-service-web-apps--functions--containers)
- [Azure Container Apps](#container-apps)
- [Application Gateway v2](#application-gateway-v2)
- [Front Door (Standard / Premium)](#front-door-standard--premium)
- [API Management](#api-management)
- [SignalR Service](#signalr-service)
- [Virtual Machines](#virtual-machines)
- [Other services](#other-services)

## App Service (Web Apps / Functions / Containers)

You can import the Key Vault certificate to the App Service by opening the `TLS/SSL Settings` from Azure Portal and selecting the `Import Key Vault Certificate` button from the `Private Key Certificate (.pfx)`.

![Private key certificate](https://user-images.githubusercontent.com/1356444/64438173-974c2380-d102-11e9-88c0-5ed34a5ce42a.png)

After importing, the App Service will automatically check for certificate updates.

- [Import a certificate from Key Vault - Add and manage TLS/SSL certificates - Azure App Service | Microsoft Docs](https://docs.microsoft.com/en-us/azure/app-service/configure-ssl-certificate?tabs=apex%2Cportal#import-a-certificate-from-key-vault)

## Container Apps

- [Import certificates from Azure Key Vault to Azure Container Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/container-apps/key-vault-certificates-manage)

## Application Gateway v2

- [TLS termination with Azure Key Vault certificates | Microsoft Docs](https://docs.microsoft.com/en-us/azure/application-gateway/key-vault-certs)

## Front Door (Standard / Premium)

Front Door (Standard / Premium) will now automatically deploy the latest version of the certificate when the Key Vault certificate is updated. Selecting `Latest` as the Key Vault certificate version will automatically update it.

- [Configure HTTPS for your custom domain - Azure Front Door | Microsoft Docs](https://docs.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-configure-https-custom-domain#using-your-own-certificate)

## API Management

- [Configure custom domain name for Azure API Management instance - Azure API Management | Microsoft Docs](https://docs.microsoft.com/en-us/azure/api-management/configure-custom-domain)

## SignalR Service

- [Configure a custom domain for Azure SignalR Service - Azure SignalR Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-signalr/howto-custom-domain)

## Virtual Machines

- [Azure Key Vault VM Extension for Windows - Azure Virtual Machines | Microsoft Docs](https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/key-vault-windows)
- [Azure Key Vault VM Extension for Linux - Azure Virtual Machines | Microsoft Docs](https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/key-vault-linux)
- [Tutorial: Secure a web server with TLS/SSL certificates - Azure Virtual Machines | Microsoft Docs](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/tutorial-secure-web-server)

## Other services

The issued certificate can be downloaded from Key Vault and used elsewhere, either in Azure or outside Azure.

- [Export certificates from Azure Key Vault | Microsoft Docs](https://docs.microsoft.com/en-us/azure/key-vault/certificates/how-to-export-certificate)