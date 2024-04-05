## Verified CA

- [ZeroSSL](https://zerossl.com/documentation/acme/)
- [Google Trust Services](https://cloud.google.com/certificate-manager/docs/public-ca-tutorial)
- [SSL.com](https://www.ssl.com/how-to/order-free-90-day-ssl-tls-certificates-with-acme/)
- [Entrust](https://www.entrust.com/)

## App settings

- `Acmebot:ExternalAccountBinding:KeyId`
  - Key identifier for the external account
- `Acmebot:ExternalAccountBinding:HmacKey`
  - HMAC key for the external account
- `Acmebot:ExternalAccountBinding:Algorithm`
  - MAC algorithm used to sign the JWS (supports HS256, HS384 and HS512, default: **HS256**)
