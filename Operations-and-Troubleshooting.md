# Operations and Troubleshooting

Use this page when certificate issuance, renewal, revocation, authentication, or Azure integration does not behave as expected.

## Start with these checks

Before investigating a specific error, confirm the following:

- The Function App is running and reachable.
- App Service Authentication is configured the way your deployment expects.
- The target Key Vault is reachable and the deployed identity can manage certificates.
- The DNS provider configuration matches the zone you are validating.
- Application Insights is enabled so execution details are available.

## Where to look first

### Dashboard and operation status

- If you triggered a certificate operation from the dashboard or REST API, check the returned operation URL from the `Location` header.
- A `202 Accepted` response means the operation is still running.
- A `500 Internal Server Error` response means the operation failed and you should inspect Function App logs or Application Insights.

Related page:

- [REST API](https://github.com/shibayan/keyvault-acmebot/wiki/REST-API)

### Function App monitoring

Use Azure Functions monitoring to confirm whether the request reached the app and which step failed.

- [Monitor executions in Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-monitoring)
- [Enable streaming execution logs in Azure Functions](https://learn.microsoft.com/azure/azure-functions/streaming-logs)
- [Analyze Azure Functions telemetry in Application Insights](https://learn.microsoft.com/azure/azure-functions/analyze-telemetry-data)

If you do not see expected telemetry, review:

- [Application Insights logs are missing or incorrect for Azure Function App](https://learn.microsoft.com/troubleshoot/azure/azure-functions/monitoring/functions-monitoring-appinsightslogs)

## Common issues

### DNS validation fails

Typical causes:

- The configured DNS provider does not control the target public zone.
- The deployed identity or API token does not have permission to create and delete `_acme-challenge` TXT records.
- DNS propagation is slower than expected.
- The request uses a private or internal DNS zone instead of a public ACME-validatable zone.

What to verify:

- The provider-specific settings in the Function App are correct.
- The token, key, or identity has the required zone-level permissions.
- The TXT record is actually created during validation.
- Custom DNS providers return the expected API shapes.

Related page:

- [DNS Provider Configuration](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Provider-Configuration)

### Key Vault access is denied

Typical causes:

- The Function App identity does not have certificate management permissions.
- The Key Vault permission model was changed from access policies to Azure RBAC, or vice versa, without adding equivalent permissions.
- The app is pointing to the wrong Key Vault URI.

What to verify:

- The vault reference in `Acmebot__VaultBaseUrl` is correct.
- If the vault uses Azure RBAC, the identity has a certificate management role such as `Key Vault Certificates Officer`.
- If the vault uses access policies, the identity has certificate permissions required for create, update, renew, and delete operations.

References:

- [Certificate access control](https://learn.microsoft.com/azure/key-vault/certificates/certificate-access-control)
- [Provide access to Key Vault keys, certificates, and secrets with Azure role-based access control](https://learn.microsoft.com/azure/key-vault/general/rbac-guide)

### Authentication or authorization fails

Typical symptoms:

- `401 Unauthorized` when calling the REST API.
- `403 Forbidden` after sign-in.
- A signed-in caller can access the dashboard but cannot issue or revoke certificates.

What to verify:

- Host key requests include `X-Functions-Key`.
- Microsoft Entra ID requests include a bearer token for the correct audience.
- App Service Authentication is configured with the correct provider and tenant.
- If app roles are enabled, the caller token contains the required role.

References:

- [Authentication Methods for REST API](https://github.com/shibayan/keyvault-acmebot/wiki/Authentication-Methods-for-REST-API)
- [App Role-Based Authorization](https://github.com/shibayan/keyvault-acmebot/wiki/App-Role-Based-Authorization)
- [Work with user identities in Azure App Service authentication](https://learn.microsoft.com/azure/app-service/configure-authentication-user-identities)

### Renewal does not run when expected

Typical causes:

- You are expecting local-time execution while the app is still running on UTC.
- `WEBSITE_TIME_ZONE` is configured on a Linux Flex Consumption or Linux Consumption plan, where it is not supported.
- The app has insufficient permissions to update DNS or Key Vault objects during renewal.

What to verify:

- Renewal begins according to `Acmebot__RenewBeforeExpiry`.
- The timer schedule expectation is based on UTC unless your hosting plan supports `WEBSITE_TIME_ZONE`.
- The same DNS and Key Vault permissions used for first issuance are still valid.

References:

- [Frequently Asked Questions](https://github.com/shibayan/keyvault-acmebot/wiki/Frequently-Asked-Questions)
- [Azure Functions timer trigger](https://learn.microsoft.com/azure/azure-functions/functions-bindings-timer#ncrontab-time-zones)

### Logs are missing or incomplete

Typical causes:

- Application Insights is not connected.
- Sampling is hiding some successful executions.
- The app is streaming built-in logs from only one instance while the app is scaled out.

What to verify:

- `APPLICATIONINSIGHTS_CONNECTION_STRING` is configured.
- Live Metrics is used when monitoring multi-instance or Linux Consumption workloads.
- Sampling settings are understood before assuming execution did not happen.

References:

- [Monitor Azure Functions](https://learn.microsoft.com/azure/azure-functions/monitor-functions)
- [Monitor executions in Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-monitoring)

## Suggested troubleshooting workflow

1. Reproduce the problem with one certificate or one API request.
2. Capture the operation URL or the exact HTTP status code.
3. Check the Function App monitor, log stream, or Application Insights for the failing invocation.
4. Isolate the failure domain: DNS provider, Key Vault, authentication, or downstream Azure integration.
5. Fix permissions or configuration first, then retry the operation.

## After the certificate is issued

If issuance succeeds but your service still does not present the new certificate, the remaining issue is usually on the consuming Azure service side.

Use this page for service-specific follow-up:

- [How to Use in Azure Services](https://github.com/shibayan/keyvault-acmebot/wiki/How-to-Use-in-Azure-Services)

## Related pages

- [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started)
- [DNS Provider Configuration](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Provider-Configuration)
- [REST API](https://github.com/shibayan/keyvault-acmebot/wiki/REST-API)
- [Frequently Asked Questions](https://github.com/shibayan/keyvault-acmebot/wiki/Frequently-Asked-Questions)