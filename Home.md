# Acmebot Documentation

Acmebot automates ACME certificate issuance, renewal, and revocation with Azure Key Vault. It is designed for Azure-hosted workloads that need reliable certificate lifecycle management without manual intervention.

## Prerequisites

- An Azure subscription
- An Azure Key Vault (existing or created during deployment)
- A DNS provider for the public zone you want to validate
- An email address for ACME account registration

## Quick start

If you are deploying Acmebot for the first time, follow these pages in order:

1. [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started)
2. [DNS Providers](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Providers)
3. [External Account Binding](https://github.com/shibayan/keyvault-acmebot/wiki/External-Account-Binding) — if your ACME CA requires it
4. [Role-Based Authorization](https://github.com/shibayan/keyvault-acmebot/wiki/Role-Based-Authorization) — if you want to control who can issue or revoke certificates

## Documentation

### Deployment and configuration

| Page | Description |
| --- | --- |
| [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started) | Deploy Acmebot and configure the initial settings |
| [DNS Providers](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Providers) | Set up DNS-01 validation for your DNS provider |
| [External Account Binding](https://github.com/shibayan/keyvault-acmebot/wiki/External-Account-Binding) | Configure EAB for CAs that require it |

### Security

| Page | Description |
| --- | --- |
| [API Authentication](https://github.com/shibayan/keyvault-acmebot/wiki/API-Authentication) | Authenticate with host keys or Microsoft Entra ID |
| [Role-Based Authorization](https://github.com/shibayan/keyvault-acmebot/wiki/Role-Based-Authorization) | Restrict certificate operations with app roles |

### Operations

| Page | Description |
| --- | --- |
| [REST API](https://github.com/shibayan/keyvault-acmebot/wiki/REST-API) | Issue, renew, and revoke certificates via HTTP |
| [Azure Service Integration](https://github.com/shibayan/keyvault-acmebot/wiki/Azure-Service-Integration) | Consume Key Vault certificates from Azure services |
| [Troubleshooting](https://github.com/shibayan/keyvault-acmebot/wiki/Troubleshooting) | Diagnose DNS, Key Vault, and authentication issues |
| [FAQ](https://github.com/shibayan/keyvault-acmebot/wiki/FAQ) | Common questions about renewal, cost, and upgrades |

### Community

| Page | Description |
| --- | --- |
| [Community Resources](https://github.com/shibayan/keyvault-acmebot/wiki/Community-Resources) | Blog posts, walkthroughs, and screencasts |

## Typical workflow

1. Deploy Acmebot to Azure.
2. Configure the DNS provider for DNS-01 validation.
3. Enable authentication and optional role-based authorization.
4. Issue certificates from the dashboard or REST API.
5. Let Acmebot renew certificates automatically and consume them from Azure services.