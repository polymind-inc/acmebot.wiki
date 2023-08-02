## Verified CA

- [ZeroSSL](https://zerossl.com/documentation/acme/)
- [Google Trust Services](https://cloud.google.com/certificate-manager/docs/public-ca-tutorial)

## App settings

- `Acmebot:ExternalAccountBinding:KeyId`
  - Key identifier for the external account
- `Acmebot:ExternalAccountBinding:HmacKey`
  - HMAC key for the external account
- `Acmebot:ExternalAccountBinding:Algorithm`
  - MAC algorithm used to sign the JWS (default: HS256 / HS384 / HS512)