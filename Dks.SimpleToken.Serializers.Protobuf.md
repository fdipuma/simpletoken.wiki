Dks.SimpleToken.Serializers.Protobuf [![NuGet Version](https://img.shields.io/nuget/v/Dks.SimpleToken.Serializers.Protobuf.svg?style=flat)](https://www.nuget.org/packages/Dks.SimpleToken.Serializers.Protobuf/) 
=================

### Installation

```powershell
PM> Install-Package Dks.SimpleToken.Serializers.Protobuf
```

This library is targeting both .NET Standard 1.3 and .NET 4.5.

### Description

This library provides an implementation of `ISecureTokenSerializer` which uses Google Protocol Buffers (with the aid of [`protobuf-net`][1]) for secure token serialization and deserialization.

This grants smaller token size (compared to Json) which helps when transmitting the token over the network.

### Example Usage

When creating a new `DefaultSecureTokenProvider` just provide a new instance of `ProtobufSecureTokenSerializer` inside the constructor:

```csharp
var protector = new AESSecureTokenProtector(new AESEncryptionConfiguration { Key = "mySuperSecretKey" }); // we use the default one for this example
var serializer = new ProtobufSecureTokenSerializer();

var provider = new DefaultSecureTokenProvider(serializer, protector);
````
## License

This library is provided free of charge, under the terms of the MIT license.

 [1]: https://github.com/mgravell/protobuf-net