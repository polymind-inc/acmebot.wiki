## Function Key (without Easy Auth)

### 1. Get functions host key

Obtain the Functions host key from Azure Portal and call the API.

- `X-Functions-Key`: Functions Host Key

```csharp
var httpClient = new HttpClient();

httpClient.DefaultRequestHeaders.TryAddWithoutValidation("X-Functions-Key", "<functions host key>");

var response = await httpClient.GetStringAsync("https://***.azurewebsites.net/api/certificates");

Console.WriteLine(response);
```

- https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger?tabs=python-v2%2Cin-process%2Cfunctionsv2&pivots=programming-language-csharp#authorization-scopes-function-level

## Azure AD Authentication

### 1. Exposing APIs in Acmebot AD Applications

Add a new API scope for the Azure AD Application that was automatically generated when the App Service Authentication configuration was added.

- https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-configure-app-expose-web-apis#add-a-scope

Pre-configured sample: https://github.com/shibayan/terraform-azurerm-keyvault-acmebot/blob/master/example

### 2. Create a Service Principal

Create a new service principal for the client application to obtain an access token.

- https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal

### 3. Add Key Vault Acmebot permissions to Service Principal

Add the permissions for the API added in step 1 to the service principal.

- https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-configure-app-access-web-apis

### 4. Acquire an Access Token

Use MSAL to obtain the necessary access token and call the API.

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