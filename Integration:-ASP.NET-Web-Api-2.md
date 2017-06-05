Dks.SimpleToken.Validation.WebAPI [![NuGet Version](https://img.shields.io/nuget/v/Dks.SimpleToken.Validation.WebAPI.svg?style=flat)](https://www.nuget.org/packages/Dks.SimpleToken.Validation.WebAPI/) 
=================

### Installation

```powershell
PM> Install-Package Dks.SimpleToken.Validation.WebAPI
```

This library is targeting NET Framework 4.5+.

### Description

This library integrates `Dks.SimpleToken` with ASP .NET Web API 2, allowing token validation inside controllers using an `ActionFilter`. It allows different validation scenarios like automatic matching of token embedded data with action method parameters.

When using `ValidateToken` attribute in an action method the secure token will be automatically retrieved from HTTP Header or Query String (in this sequence) and then validated. If the token is not present, is invalid or is expired the Filter will automatically return an error to the caller (401 Unauthorized).

You may also add parameters to `ValidateToken` attribute and it will also validate any action parameter name/value pair with data contained inside the secure token. If token `Data` property does not contain a key/value pair which matches the name and value of the provided method parameter, the filter will return another error to the caller (403 Forbidden).

You may customize the HTTP header name and the Query string parameter name from where the Filter will fetch the token by providing custom values inside the constructor of `ValidateTokenOptions`, that will be registered inside the `IServiceCollection` at the application startup.

### Example Usage

Initialize the library at application startup:

```csharp
using System.Web.Http;

namespace WebApplication
{
    public static class WebApiConfig
    {
        public static void Register(HttpConfiguration config)
        {
            // Other Web API configuration.

            // configure HTTP header and/or query string parameter where to retrieve the token (optional)
            // default values are `X-Secure-Token` for header and `token` for query string
            var options = new ValidateFilterOptions("Custom-Header", "custom-query-param");

            // configure using the DEFAULT implementation:
            var aesConfig = new AESEncryptionConfiguration("mySuperSecretKey");
            config.AddDefaultSecureTokenProvider(aesConfig, options); // options parameter is optional

            // OR configure using custom ISecureTokenSerializer and ISecureTokenProtector:
            ISecureTokenSerializer serializer = GetMyCustomSerializer(); // create your custom serializer
            ISecureTokenProtectorserializer = GetMyCustomProtector(); // create your custom protector
            config.AddDefaultSecureTokenProvider(protector, serializer, options); // options parameter is optional

            // OR configure using a custom ISecureTokenProvider implementation:
            ISecureTokenProvider provider = GetMyCustomProvider(); // create your custom provider
            config.AddCustomSecureTokenProvider(provider, options); // options parameter is optional
        }
    }
}
````
By default the Filter will check for the token inside the `X-Secure-Token` header, and if not found inside `token` query string parameter.

Use inside controllers:

```csharp
public class FooController : ApiController
{
    [ValidateToken] // this will validate the token and check its expiration
    // if invalid or expired the action method will not be invoked and ASP.NET will return an 401/403 error
    public IActionResult Get()
    {
        // get custom data using the extension methods
        var token = this.GetSecureToken();
        var customData = token.Data["MyCustomDataId"];

        return Ok(customData);
    }

    [ValidateToken("name")] // this will validate the token and check its expiration and will check if token data contains a "name" attribute and validate if this attribute matches the string name param of GetByName method
    public IActionResult GetByName(string name)
    {
        // name MUST match token.Data["name"]

        // note: if token is invalid or token data does not contain a name that is equal to the name parameter of this method the action will not be executed and a 401/403 error will be returned

        return Ok(name);
    }   
}
```
## License

This library is provided free of charge, under the terms of the MIT license.