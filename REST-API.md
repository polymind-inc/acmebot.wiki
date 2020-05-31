# REST API

If you only want to use the API externally, disable App Service Authentication and use the Azure Functions Host Key to execute the API.

## Add Certificate

### Request

```
POST /api/add-certificate
```

#### Payload

```json
{
  "DnsNames": ["contoso.com", "www.contoso.com"]
}
```

### Response

```
201 Accepted
Location: /api/add-certificate/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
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
