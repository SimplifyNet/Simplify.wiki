# Simplify.Resources Documentation

Provides `StringTable.Entry` ambient context and `ResourcesStringTable`, `IResourcesStringTable` for retrieving strings from assembly resource files.

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Resources/)

## Basic Example

Retrieve a string from the executing assembly:

```csharp
var str = StringTable.Entry["FooString"];
```

The resource file should be named `ProgramResources.resx` and set as `Embedded Resource`.
The assembly's default namespace should match the assembly name.

## Custom ResourcesStringTable

You can create a custom `ResourcesStringTable` instance with a custom assembly from which to retrieve resources:

```csharp
var rst = new ResourcesStringTable(Assembly.GetAssembly(typeof(MyType)), "ProgramResources");
var str = rst["FooString"];
```

Specify a resources root name via the third `baseName` parameter (the assembly name is used by default; override it when the resources root name does not match the assembly name):

```csharp
var rst = new ResourcesStringTable(Assembly.GetAssembly(typeof(MyType)), "ProgramResources", "YourResourcesRootName");
var str = rst["FooString"];
```
