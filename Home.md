# Acmebot Documentation

Acmebot automates the issuance, renewal, and revocation of ACME certificates with Azure Key Vault. It is designed for Azure-hosted workloads that need reliable certificate lifecycle management without manual renewal work.

This wiki focuses on first deployment, DNS validation, API access, and consuming issued certificates from Azure services.

## What you need

Prepare the following before you start:

- An Azure subscription
- An Azure Key Vault
  - You can use an existing vault, or create one during deployment
- A DNS provider for the public zone you want to validate
- An email address for ACME account registration

## Start here

If you are deploying Acmebot for the first time, use these pages in order:

1. [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started)
2. [DNS Provider Configuration](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Provider-Configuration)
3. [External Account Binding](https://github.com/shibayan/keyvault-acmebot/wiki/External-Account-Binding) if your ACME CA requires it
4. [App Role-Based Authorization](https://github.com/shibayan/keyvault-acmebot/wiki/App-Role-Based-Authorization) if you want role-based access control for issuance and revocation

## Documentation map

### Deployment and setup

- [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started)
- [DNS Provider Configuration](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Provider-Configuration)
- [External Account Binding](https://github.com/shibayan/keyvault-acmebot/wiki/External-Account-Binding)

### Security and authorization

- [App Role-Based Authorization](https://github.com/shibayan/keyvault-acmebot/wiki/App-Role-Based-Authorization)
- [Authentication Methods for REST API](https://github.com/shibayan/keyvault-acmebot/wiki/Authentication-Methods-for-REST-API)

### Operations and integration

- [Frequently Asked Questions](https://github.com/shibayan/keyvault-acmebot/wiki/Frequently-Asked-Questions)
- [Operations and Troubleshooting](https://github.com/shibayan/keyvault-acmebot/wiki/Operations-and-Troubleshooting)
- [How to Use in Azure Services](https://github.com/shibayan/keyvault-acmebot/wiki/How-to-Use-in-Azure-Services)
- [REST API](https://github.com/shibayan/keyvault-acmebot/wiki/REST-API)

### Community resources

- [Blog Posts and Screencasts](https://github.com/shibayan/keyvault-acmebot/wiki/Blog-Posts-and-Screencasts)

## Common tasks

- Deploy Acmebot for the first time: [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started)
- Configure DNS-01 validation: [DNS Provider Configuration](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Provider-Configuration)
- Protect the dashboard and API: [Authentication Methods for REST API](https://github.com/shibayan/keyvault-acmebot/wiki/Authentication-Methods-for-REST-API) and [App Role-Based Authorization](https://github.com/shibayan/keyvault-acmebot/wiki/App-Role-Based-Authorization)
- Integrate issued certificates with Azure services: [How to Use in Azure Services](https://github.com/shibayan/keyvault-acmebot/wiki/How-to-Use-in-Azure-Services)
- Troubleshoot issuance, renewal, and integration failures: [Operations and Troubleshooting](https://github.com/shibayan/keyvault-acmebot/wiki/Operations-and-Troubleshooting)
- Review common maintenance questions: [Frequently Asked Questions](https://github.com/shibayan/keyvault-acmebot/wiki/Frequently-Asked-Questions)

## Typical workflow

1. Deploy Acmebot to Azure.
2. Configure the DNS provider used for DNS-01 validation.
3. Enable authentication and optional role-based authorization.
4. Issue certificates from the dashboard or API.
5. Let Acmebot renew certificates automatically and consume them from Azure services.