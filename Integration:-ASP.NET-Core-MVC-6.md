Dks.SimpleToken.Validation.MVC6 [![NuGet Version](https://img.shields.io/nuget/v/Dks.SimpleToken.Validation.MVC6.svg?style=flat)](https://www.nuget.org/packages/Dks.SimpleToken.Validation.MVC6/) 
=================

### Installation

```powershell
PM> Install-Package Dks.SimpleToken.Validation.MVC6
```

This library is targeting NET Standard 1.6.

### Description

This library integrates `Dks.SimpleToken` with ASP .NET Core MVC 6, allowing token validation inside controllers using an `ActionFilter`. It allows different validation scenarios like automatic matching of token embedded data with action method parameters.

When using `ValidateToken` attribute in an action method the secure token will be automatically retrieved from HTTP Header or Query String (in this sequence) and then validated. If the token is not present, is invalid or is expired the Filter will automatically return an error to the caller (401 Unauthorized).

You may also add a `MatchTokenData` attribute after `ValidateToken` attribute, which will also validate any action parameter name/value pair with data contained inside the secure token. If token `Data` property does not contain a key/value pair which matches the name and value of the provided method parameter, the filter will return another error to the caller (403 Forbidden).

You may customize the HTTP header name and the Query string parameter name from where the Filter will fetch the token by providing custom values inside the constructor of `ValidateTokenOptions`, that will be registered inside the `IServiceCollection` at the application startup.

### Example Usage

Initialize the library at application startup:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // other services registration 

    // for this example we will use the default ISecureTokenProvider
    var provider = DefaultSecureTokenProvider.Create(new AESEncryptionConfiguration("mySuperSecretKey"));
    
    services.AddSingleton<ISecureTokenProvider>(provider); // register the provider
    services.AddSingleton(new ValidateTokenOptions(
        secureTokenHeader: "X-My-Custom-Header",
        secureTokenQueryParameter: "my-custom-query-string-parameter"
    )); // register options for retrieving token from header and/or query string
    // default values are `X-Secure-Token` for header and `token` for query string

    services.AddMvc();
}
````

Use inside controllers:

```csharp
public class FooController : Controller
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

    [ValidateToken] // this will validate the token and check its expiration
    [MatchTokenData("name")] // this will check if token data contains a "name" attribute and if this attribute matches the string name param of GetByName method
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

 [1]: https://github.com/mgravell/protobuf-net