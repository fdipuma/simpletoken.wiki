Dks.SimpleToken.SystemWeb [![NuGet Version](https://img.shields.io/nuget/v/Dks.SimpleToken.SystemWeb.svg?style=flat)](https://www.nuget.org/packages/Dks.SimpleToken.SystemWeb/) 
=================

### Installation

```powershell
PM> Install-Package Dks.SimpleToken.Serializers.Protobuf
```
This library is targeting .NET 4.5.

### Description

This library provides utilities for generating and protecting tokens using classic `System.Web` namespace methods.

It offers a full `ISecureTokenProvider` implementation which internally uses `FormsAuthenticationTicket` for both protecting and serializing the token, and an implementation of `ISecureTokenProtector` which encrypts the token using `MachineKey` and can be used in conjunction with any `ISecureTokenSerializer` when creating instances of the `DefaultSecureTokenProvider`.

For more information on how to share the same *machine key* value in different servers please consult the [official MSDN documentation][1].

Regarding Forms Authentication across application please follow [this guide from Microsoft][2].

### Example Usage

#### FormsAuthSecureTokenProvider

Create a new instance and use for both token generation and validation.
```csharp
var provider = new FormsAuthSecureTokenProvider("myCustomFormsTicketName"); // the ticket name parameter is optional

// you may now use the provider
````
#### MachineKeySecureTokenProtector 

Provide a new instance of `MachineKeySecureTokenProtector` to the `DefaultSecureTokenProvider` when creating.
```csharp
var protector = new MachineKeySecureTokenProtector("myCustomPurposes"); // the purpose parameter is optional
var serializer = new SimpleJsonSecureTokenSerializer(); // for this example we use the default one

var provider = new DefaultSecureTokenProvider(serializer, protector);
// you may now use the provider
````

## License

This library is provided free of charge, under the terms of the MIT license.

 [1]: https://msdn.microsoft.com/en-us/library/ff649308.aspx#paght000007_webfarmdeploymentconsiderations
 [2]: https://msdn.microsoft.com/en-us/library/eb0zx8fc.aspx