## How much does Azure cost?

The cost per month of Azure resources required to use Acmebot is approximately as follows. In addition, there is a separate fee for Key Vault certificates.

- Azure Functions = **<$0.01**
- Storage Account = **$0.1~$0.2**
- Application Insights = **$0.01~$0.02**

If you have a very large number of certificates to manage, or if you use the management screen frequently, the amount charged will vary.

## Remove a Certificate

To Remove a certificate from the system delete it from the Key Vault. Key Vault Acmebot will no longer renew the certificate.

## Reinstalling Or Updating Key Vault Acmebot

To Reinstall or Upgrade Key Vault Acmebot without removing your certificates, ensure that the Key Vault is not removed. Key Vault Acmebot will use the exisiting certificates and vault after upgrade or reinstall.