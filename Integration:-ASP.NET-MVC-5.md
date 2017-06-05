Dks.SimpleToken.Validation.MVC5 [![NuGet Version](https://img.shields.io/nuget/v/Dks.SimpleToken.Validation.MVC5.svg?style=flat)](https://www.nuget.org/packages/Dks.SimpleToken.Validation.MVC5/) 
=================

### Installation

```powershell
PM> Install-Package Dks.SimpleToken.Validation.MVC5
```

This library is targeting NET Framework 4.5+.

### Description

This library integrates `Dks.SimpleToken` with ASP .NET MVC 5, allowing token validation inside controllers using an `ActionFilter`. It allows different validation scenarios like automatic matching of token embedded data with action method parameters.

When using `ValidateToken` attribute in an action method the secure token will be automatically retrieved from HTTP Header or Query String (in this sequence) and then validated. If the token is not present, is invalid or is expired the Filter will automatically return an error to the caller (401 Unauthorized).

You may also add parameters to `ValidateToken` attribute, and it will also validate any action parameter name/value pair with data contained inside the secure token. If token `Data` property does not contain a key/value pair which matches the name and value of the provided method parameter, the filter will return another error to the caller (403 Forbidden).

You may customize the HTTP header name and the Query string parameter name from where the Filter will fetch the token by providing custom values inside the constructor of `ValidateFilterOptions` that will be configured at startup.

### Example Usage

Initialize the library at application startup inside `Global.asax`:

```csharp

public class MvcApplication : System.Web.HttpApplication
{
    protected void Application_Start()
    {
        // standard MVC stuff
        AreaRegistration.RegisterAllAreas();
        FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
        RouteConfig.RegisterRoutes(RouteTable.Routes);
        BundleConfig.RegisterBundles(BundleTable.Bundles);

        // configure HTTP header and/or query string parameter where to retrieve the token (optional)
        // default values are `X-Secure-Token` for header and `token` for query string
        var options = new ValidateFilterOptions("Custom-Header", "custom-query-param");

        // configure SimpleToken using the DEFAULT implementation:
        AESEncryptionConfiguration aesConfig = new AESEncryptionConfiguration("mySuperSecretKey");
        MvcSimpleTokenValidator.ConfigureFilter(aesConfig, options); // options parameter is optional

        // OR configure using custom ISecureTokenProvider and ISecureTokenSerializer instances
        ISecureTokenProtector protector = GetMyCustomProtector(); // create a custom protector instance
        ISecureTokenSerializer serializer = GetMyCustomSerializer(); // create a custom serializer instance
        MvcSimpleTokenValidator.ConfigureFilter(protector, serializer, options); // options parameter is optional

        // OR configure using a custom ISecureTokenProvider instance
        var provider = GetMyCustomProvider(); // create a custom provider instance
        MvcSimpleTokenValidator.ConfigureFilter(provider, options); // second parameter is optional
    }
}
```
By default the Filter will check for the token inside the `X-Secure-Token` header, and if not found inside `token` query string parameter.

Use inside controllers:

```csharp
public class FooController : Controller
{
    [ValidateToken] // this will validate the token and check its expiration
    // if invalid or expired the action method will not be invoked and ASP.NET will return an 401/403 error
    public ActionResult Get()
    {
        // get custom data using the extension methods
        var token = this.GetSecureToken();
        var customData = token.Data["MyCustomDataId"];
        var model = new
        {
            MyCustomData = customData
        };
        return View(model);
    }

    [ValidateToken("name")] // this will validate the token and check its expiration and will check if token data contains a "name" attribute validating if this attribute matches the string name param of GetByName method
    public ActionResult GetByName(string name)
    {
        // name MUST match token.Data["name"]

        // note: if token is invalid or token data does not contain a name that is equal to the name parameter of this method the action will not be executed and a 401/403 error will be returned
  
        return View();
    }   
}
```
## License

This library is provided free of charge, under the terms of the MIT license.