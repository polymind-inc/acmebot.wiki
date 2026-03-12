# External Account Binding

Some ACME certificate authorities require External Account Binding (EAB) when you register the ACME account. Configure these settings before first use if your selected CA requires EAB.

## Before you configure EAB

- Configure EAB before the first successful ACME account registration.
- Treat the EAB key ID and HMAC key as secrets.
- Skip this section unless your selected ACME endpoint explicitly requires EAB.

## Verified ACME CAs

- [ZeroSSL](https://zerossl.com/documentation/acme/)
- [Google Trust Services](https://cloud.google.com/certificate-manager/docs/public-ca-tutorial)
- [SSL.com](https://www.ssl.com/how-to/order-free-90-day-ssl-tls-certificates-with-acme/)
- [Entrust](https://www.entrust.com/)

## App settings

- `Acmebot__ExternalAccountBinding__KeyId`
  - Key identifier provided by the ACME CA
- `Acmebot__ExternalAccountBinding__HmacKey`
  - HMAC key provided by the ACME CA
- `Acmebot__ExternalAccountBinding__Algorithm`
  - JWS MAC algorithm. Supported values: `HS256`, `HS384`, `HS512`. Default: `HS256`

## When to use this page

Use this configuration only when your chosen ACME endpoint explicitly requires EAB credentials. For CAs such as Let's Encrypt and Buypass, this section can usually be ignored.

## Next steps

- [Getting Started](https://github.com/shibayan/keyvault-acmebot/wiki/Getting-Started)
- [DNS Provider Configuration](https://github.com/shibayan/keyvault-acmebot/wiki/DNS-Provider-Configuration)
