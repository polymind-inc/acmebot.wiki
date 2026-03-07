# Authentication Methods for REST API

Acmebot supports two authentication models for API access. Choose the method that matches how your Function App is exposed.

## Choose an authentication method

- Use a Functions host key when App Service Authentication is disabled
- Use Microsoft Entra ID when App Service Authentication is enabled and you want managed API access

## Functions host key

Use this method for private or simplified integrations when Easy Auth is not enabled.

### 1. Get the Functions host key

Obtain the host key from Azure Portal and pass it in the `X-Functions-Key` header.

### 2. Call the API

```csharp
var httpClient = new HttpClient();

httpClient.DefaultRequestHeaders.TryAddWithoutValidation("X-Functions-Key", "<functions host key>");

var response = await httpClient.GetStringAsync("https://***.azurewebsites.net/api/certificates");

Console.WriteLine(response);
```

Reference:

- https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger?tabs=python-v2%2Cin-process%2Cfunctionsv2&pivots=programming-language-csharp#authorization-scopes-function-level

## Microsoft Entra ID authentication

Use this method when App Service Authentication protects the API.

### 1. Expose an API scope in the generated application registration

Add a scope to the Microsoft Entra application that was created when App Service Authentication was configured.

- https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-configure-app-expose-web-apis#add-a-scope

Pre-configured sample:

https://github.com/shibayan/terraform-azurerm-keyvault-acmebot/blob/master/example

### 2. Create a service principal for the client application

Create a client application that can request tokens for the exposed API.

- https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal

### 3. Acquire an access token and call the API

Use MSAL to request a token for the API scope and send it as a bearer token.

- https://learn.microsoft.com/en-us/azure/active-directory/develop/msal-net-initializing-client-applications

```csharp
using System.Net.Http.Headers;

using Microsoft.Identity.Client;

var app = ConfidentialClientApplicationBuilder.Create("<client id>")
    .WithClientSecret("<client secret>")
    .WithTenantId("<tenant id>")
    .Build();

var token = await app.AcquireTokenForClient(new[] { "<application uri>/.default" }).ExecuteAsync();

var httpClient = new HttpClient();

httpClient.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Bearer", token.AccessToken);

var response = await httpClient.GetStringAsync("https://***.azurewebsites.net/api/certificates");

Console.WriteLine(response);
```