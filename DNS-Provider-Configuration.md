# DNS Provider Configuration

Acmebot uses the ACME DNS-01 challenge. Configure one supported DNS provider so Acmebot can create and delete `_acme-challenge` TXT records in your zone.

## Supported DNS providers

- [Amazon Route 53](#amazon-route-53)
- [Azure DNS](#azure-dns)
- [Azure Private DNS](#azure-private-dns)
- [Cloudflare](#cloudflare)
- [DNS Made Easy](#dns-made-easy)
- [Gandi LiveDNS](#gandi-livedns)
- [GoDaddy](#godaddy)
- [Google Cloud DNS](#google-cloud-dns)
- [TransIP DNS](#transip-dns)
- [Custom DNS](#custom-dns)

> [!TIP]
> If you want to avoid storing secrets directly in Function App settings, use Key Vault references where possible.
>
> [Use Key Vault references - Azure App Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references?tabs=azure-cli)

## General guidance

- Use `__` as the hierarchical delimiter in Function App setting names so the same keys work on Flex Consumption and other Linux-based plans.
- Grant the narrowest DNS permissions that allow Acmebot to create and delete `_acme-challenge` TXT records.
- If your DNS provider has slow propagation, allow additional time before validation retries.

## Amazon Route 53

### App settings

- `Acmebot__Route53__AccessKey`
  - IAM access key
- `Acmebot__Route53__SecretKey`
  - IAM secret key
- `Acmebot__Route53__Region`
  - Default AWS region

### Required IAM permissions

Acmebot requires the following Route 53 permissions:

- `route53:ChangeResourceRecordSets`
- `route53:ListResourceRecordSets`
- `route53:ListHostedZones`

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowZoneRecordChanges",
      "Effect": "Allow",
      "Action": [
        "route53:ChangeResourceRecordSets",
        "route53:ListResourceRecordSets"
      ],
      "Resource": "arn:aws:route53:::hostedzone/YOUR_ZONE_ID"
    },
    {
      "Sid": "AllowHostedZoneListing",
      "Effect": "Allow",
      "Action": "route53:ListHostedZones",
      "Resource": "*"
    }
  ]
}
```

## Azure DNS

### App settings

- `Acmebot__AzureDns__SubscriptionId`
  - Azure subscription ID that contains the DNS zone

### Required Azure role assignment

Assign the `DNS Zone Contributor` role to the deployed application on the target DNS zone or on the containing resource group.

![Azure DNS IAM](https://user-images.githubusercontent.com/1356444/64354572-a9628f00-d03a-11e9-93c9-0c12992ca9bf.png)

## Azure Private DNS

> [!NOTE]
> Azure Private DNS support is experimental.

### App settings

- `Acmebot__AzurePrivateDns__SubscriptionId`
  - Azure subscription ID that contains the private DNS zone

### Required Azure role assignment

Assign the `Private DNS Zone Contributor` role to the deployed application on the target private DNS zone or on the containing resource group.

## Cloudflare

### App settings

- `Acmebot__Cloudflare__ApiToken`
  - API token with `Zone:Read` and `DNS:Edit` permissions

### Example token configuration

![Cloudflare API token example](https://user-images.githubusercontent.com/1356444/88080699-5c3bcd00-cbba-11ea-85ee-c882444b557d.png)

## DNS Made Easy

### App settings

- `Acmebot__DnsMadeEasy__ApiKey`
- `Acmebot__DnsMadeEasy__SecretKey`
  - DNS Made Easy API credentials

## Gandi LiveDNS

### App settings

- `Acmebot__Gandi__ApiKey`
  - Gandi LiveDNS API key

## GoDaddy

### App settings

- `Acmebot__GoDaddy__ApiKey`
- `Acmebot__GoDaddy__ApiSecret`
  - GoDaddy API credentials

> [!CAUTION]
> GoDaddy API access is generally limited to accounts with more than 50 domains. If configuration looks correct but you still receive a `fetch error`, the account may not have the necessary API entitlement.

## Google Cloud DNS

### App settings

- `Acmebot__GoogleDns__KeyFile64`
  - Base64-encoded Google Cloud service account key JSON

### Generate the key file

1. Create a service account with Cloud DNS read/write access.
2. Generate and download a JSON key file.
3. Base64-encode the file contents.
4. Store the encoded value in the `Acmebot__GoogleDns__KeyFile64` application setting.

Required OAuth scope:

- `https://www.googleapis.com/auth/ndev.clouddns.readwrite`

## TransIP DNS

### App settings

- `Acmebot__TransIp__CustomerName`
  - TransIP account name
- `Acmebot__TransIp__PrivateKeyName`
  - Name of the private key stored in Azure Key Vault

---

## Custom DNS

Use this option when your DNS provider is not supported natively.

### App settings

- `Acmebot__CustomDns__Endpoint`
  - Base URL of your custom DNS API
- `Acmebot__CustomDns__ApiKey`
  - API key for the custom DNS API
- `Acmebot__CustomDns__ApiKeyHeaderName`
  - Header name used for API key authentication. Default: `X-Api-Key`
- `Acmebot__CustomDns__PropagationSeconds`
  - Delay to wait for DNS propagation. Default: `180`

### Required API contract

All routes below are relative to `Acmebot__CustomDns__Endpoint`.

#### List zones

- `GET zones`

Response body:

```json
[
  {
    "id": "example_com",
    "name": "example.com",
    "nameServers": ["x.x.x.x", "y.y.y.y"]
  }
]
```

#### Upsert a TXT record

- `PUT zones/{zoneId}/records/{recordName}`
- Example: `zones/example_com/records/_acme-challenge.example.com`

Request body:

```json
{
  "type": "TXT",
  "ttl": 60,
  "values": ["xxxxxx", "yyyyyy"]
}
```

#### Delete a TXT record

- `DELETE zones/{zoneId}/records/{recordName}`

### Related projects

- Official sample provider
  - [Custom DNS sample provider](https://github.com/shibayan/keyvault-acmebot/tree/master/samples/CustomDns)
- Loopia provider
  - [Acmebot.Provider.Loopia](https://github.com/Yavari/Acmebot.Provider.Loopia)

## Next steps

- [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started)
- [External Account Binding](https://github.com/shibayan/keyvault-acmebot/wiki/External-Account-Binding)