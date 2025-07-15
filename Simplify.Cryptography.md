# Simplify.Cryptography Documentation

Provides `MD5` class for MD5 cryptography operations.

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Cryptography/)

### Methods

```csharp
// Get the MD5 hash code of an input string.
public static string GetHash(string input);

// Verify a hash against a string.
public static bool VerifyHash(string input, string hash);
```