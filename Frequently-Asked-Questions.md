# Frequently Asked Questions

## How does automatic renewal work?

Acmebot automatically renews existing ACME certificates 30 days before expiration by default. The renewal check runs at `00:00 UTC`.

If you need the timer to run in a different time zone, configure `WEBSITE_TIME_ZONE` on the Function App:

- [Azure Functions timer trigger time zones](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer?tabs=csharp#ncrontab-time-zones)

## How much does Acmebot cost to run in Azure?

Typical monthly platform costs are approximately:

- Azure Functions: **<$0.01**
- Storage Account: **$0.10-$0.20**
- Application Insights: **$0.01-$0.02**

Certificate charges from Azure Key Vault are billed separately. Actual cost depends on certificate volume, renewal activity, and how often the dashboard or API is used.

## How do I remove a certificate?

Delete the certificate from Azure Key Vault. Once the certificate is removed, Acmebot stops renewing it.

## How do I reinstall or upgrade Acmebot without losing certificates?

Keep the Key Vault and its certificates in place during reinstall or upgrade. Acmebot will continue using the existing vault and certificates after deployment.

## How do I add or remove SANs from an existing certificate?

Acmebot uses the Key Vault certificate policy as configured. To change SAN entries, update the certificate policy in Azure Key Vault.

- [About Azure Key Vault certificate policies](https://learn.microsoft.com/en-us/azure/key-vault/certificates/about-certificates#certificate-policy)