# Quick Start

### Installation

```powershell
PM> Install-Package Dks.SimpleToken.Core
```

### Authorization Server

```csharp
var config = new AESEncryptionConfiguration("my-secret-key");
var provider = DefaultSecureTokenProvider.Create(config);

var token = provider.GenerateToken(new { UserId = 12 }, 120); // token will expire in 120 seconds

// return token to user
```

### Resource server

```csharp
var config = new AESEncryptionConfiguration("my-secret-key");
var provider = DefaultSecureTokenProvider.Create(config);

var validated = provider.ValidateAndGetData(token);
// this will throw SecurityException if invalid or expired

if(validated.Data["UserId"] != "12")


// return token to user
```
