# How to Use in Azure Services

Certificates issued by Acmebot are stored in Azure Key Vault, which makes them easy to consume from other Azure services. This page links to the Microsoft guidance for common integration targets.

Certificate update behavior differs by service. Some services track the latest Key Vault certificate version automatically, while others require an explicit import or sync step during initial setup.

## Supported integration scenarios

- [App Service (Web Apps / Functions / Containers)](#app-service-web-apps--functions--containers)
- [Azure Container Apps](#azure-container-apps)
- [Application Gateway v2](#application-gateway-v2)
- [Front Door (Standard / Premium)](#front-door-standard--premium)
- [API Management](#api-management)
- [SignalR Service](#signalr-service)
- [Virtual Machines](#virtual-machines)
- [Other services](#other-services)

## App Service (Web Apps / Functions / Containers)

Import the Key Vault certificate from `TLS/SSL Settings` by choosing `Import Key Vault Certificate` under `Private Key Certificate (.pfx)`.

After import, App Service checks for newer certificate versions automatically.

![Import Key Vault certificate into App Service](https://user-images.githubusercontent.com/1356444/64438173-974c2380-d102-11e9-88c0-5ed34a5ce42a.png)

- [Import a certificate from Key Vault - Add and manage TLS/SSL certificates - Azure App Service | Microsoft Learn](https://learn.microsoft.com/azure/app-service/configure-ssl-certificate#import-a-certificate-from-key-vault)

## Azure Container Apps

Use Key Vault certificate integration to import and rotate certificates for your Container Apps environment.

- [Import certificates from Azure Key Vault to Azure Container Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/container-apps/key-vault-certificates-manage)

## Application Gateway v2

Application Gateway v2 can reference certificates stored in Key Vault for TLS termination.

- [TLS termination with Azure Key Vault certificates | Microsoft Learn](https://learn.microsoft.com/azure/application-gateway/key-vault-certs)

## Front Door (Standard / Premium)

When Front Door is configured to use the `Latest` version of a Key Vault certificate, it can roll forward automatically as newer versions are published.

- [Configure HTTPS for your custom domain - Azure Front Door | Microsoft Learn](https://learn.microsoft.com/azure/frontdoor/standard-premium/how-to-configure-https-custom-domain#use-your-own-certificate)

## API Management

Use Key Vault-backed certificates for custom domains in Azure API Management.

- [Configure custom domain name for Azure API Management instance - Azure API Management | Microsoft Learn](https://learn.microsoft.com/azure/api-management/configure-custom-domain)

## SignalR Service

Use the certificate in Key Vault to configure a custom domain for Azure SignalR Service.

- [Configure a custom domain for Azure SignalR Service - Azure SignalR Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-signalr/howto-custom-domain)

## Virtual Machines

For VM workloads, retrieve the certificate with the Key Vault VM extension or install it through your own provisioning workflow.

- [Azure Key Vault VM Extension for Windows - Azure Virtual Machines | Microsoft Learn](https://learn.microsoft.com/azure/virtual-machines/extensions/key-vault-windows)
- [Azure Key Vault VM Extension for Linux - Azure Virtual Machines | Microsoft Learn](https://learn.microsoft.com/azure/virtual-machines/extensions/key-vault-linux)
- [Tutorial: Secure a web server with TLS/SSL certificates - Azure Virtual Machines | Microsoft Learn](https://learn.microsoft.com/azure/virtual-machines/linux/tutorial-secure-web-server)

## Other services

You can also export certificates from Key Vault and use them in services outside the built-in Azure integrations.

- [Export certificates from Azure Key Vault | Microsoft Learn](https://learn.microsoft.com/azure/key-vault/certificates/how-to-export-certificate)