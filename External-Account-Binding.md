# External Account Binding

Some ACME certificate authorities require External Account Binding (EAB) when you register the ACME account. Configure these settings before first use if your selected CA requires EAB.

## Verified ACME CAs

- [ZeroSSL](https://zerossl.com/documentation/acme/)
- [Google Trust Services](https://cloud.google.com/certificate-manager/docs/public-ca-tutorial)
- [SSL.com](https://www.ssl.com/how-to/order-free-90-day-ssl-tls-certificates-with-acme/)
- [Entrust](https://www.entrust.com/)

## App settings

- `Acmebot:ExternalAccountBinding:KeyId`
  - Key identifier provided by the ACME CA
- `Acmebot:ExternalAccountBinding:HmacKey`
  - HMAC key provided by the ACME CA
- `Acmebot:ExternalAccountBinding:Algorithm`
  - JWS MAC algorithm. Supported values: `HS256`, `HS384`, `HS512`. Default: `HS256`

## When to use this page

Use this configuration only when your chosen ACME endpoint explicitly requires EAB credentials. For CAs such as Let's Encrypt and Buypass, this section can usually be ignored.
