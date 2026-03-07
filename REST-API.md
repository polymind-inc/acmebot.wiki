# REST API

Acmebot exposes an HTTP API for certificate issuance, renewal, revocation, and operation tracking. Certificate operations are asynchronous and return a status URL in the `Location` header.

## Authentication

You can call the API in one of the following ways:

- Disable App Service Authentication and use a Functions host key
- Keep App Service Authentication enabled and use a bearer token

For authentication examples, see:

- [Authentication Methods for REST API](https://github.com/shibayan/keyvault-acmebot/wiki/Authentication-Methods-for-REST-API)

## Common headers

- `Content-Type: application/json`
- `X-Functions-Key: <functions host key>` when using host key authentication
- `Authorization: Bearer <access token>` when using Microsoft Entra ID authentication

## Issue a certificate

### Request

```
POST /api/certificate
```

### Payload

```json
{
  "DnsNames": ["contoso.com", "www.contoso.com"]
}
```

### Responses

```
202 Accepted
Location: /api/state/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

```
400 Bad Request

{
  "errors": {
    "DnsNames": [
      "The DnsNames is required."
    ]
  },
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "traceId": "00-e2468d29d2988e4490e92e2768b622b0-92d30024b7066e4d-00"
}
```

```
401 Unauthorized
```

## Renew a certificate

### Request

```
POST /api/certificate/{certificate-name}/renew
```

### Responses

```
202 Accepted
Location: /api/state/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

```
401 Unauthorized
```

## Revoke a certificate

### Request

```
POST /api/certificate/{certificate-name}/revoke
```

### Responses

```
202 Accepted
Location: /api/state/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

```
401 Unauthorized
```

## Poll an asynchronous operation

Use the URL from the `Location` header to check operation status.

### Request

```
GET /api/state/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### Responses

```
200 OK
```

```
202 Accepted
Location: /api/state/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

```
500 Internal Server Error
```