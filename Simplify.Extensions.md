# Simplify.Extensions Documentation

> **Note:** This package content has been moved to the `Simplify.System` package. Please use `Simplify.System` for updated functionality.

Provides system classes extensions.

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Extensions/) and [source package](https://www.nuget.org/packages/Simplify.Extensions.Sources/)

### Bytes extensions

```csharp
// Converts bytes array to a string.
public static string GetString(this byte[] bytes);
```

### Double extensions

```csharp
// Checking what two double values most likely the same ( the difference between values is less than Epsilon)
public static bool AreSameAs(this double a, double b);
```

### String extensions

```csharp
// Convert string to the bytes array.
public static byte[] ToBytesArray(this string str);

// Converts the specified string representation of a date and time to its DateTime? equivalent using the specified format, invariant culture format information. The format of the string representation must match at least one of the specified formats exactly. The method returns a value if the conversion succeeded otherwise null
public static DateTime? TryToDateTimeExact(this string s, string format);
```

### DateTime extensions

```csharp
// Removes milliseconds from the DateTime
public static DateTime TrimMilliseconds(this DateTime dt);
```
