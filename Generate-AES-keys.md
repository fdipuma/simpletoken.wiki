## How to generate a new AES key:

The default `ISecureTokenProtector` will accept a standard AES key in Base64 format.

Please **DO NOT USE THE KEY PROVIDED IN THE EXAMPLES** as it is no secret at all.

You may generate a new key in C# using the following code:

```csharp
string key;
using(var aes = System.Security.Cryptography.Aes.Create())
{
    // set the following parameters to what you will use inside
    // AESEncryptionConfiguration:
    aes.Mode = CipherMode.CBC; // this is the default mode
    aes.KeySize = 256; // this is the default size

    // generate the key
    aes.GenerateKey();

    // convert to Base 64
    key = Convert.ToBase64String(aes.Key);
}
// now key contains a base 64 encoded key ready for AESEncryptionConfiguration
```
Store this key in a secure place for both the token generating service and the token validation service.
Typically you would store the key inside the Web.config file (better if in encrypted format), a json configuration file for ASP.NET Core or using Azure Key Vault and similar services.