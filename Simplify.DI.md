# Simplify.DI Documentation

Decouples users and frameworks (that are based on Simplify.DI) from dependency on [IOC containers](https://en.wikipedia.org/wiki/Inversion_of_control). Instead of that, they will only depend on Simplify.DI interface.

Disciplines and unifies dependencies registration, verification and objects creation.

Provides `DIContainer.Current` ambient context as centralized IOC container.
Provides unified Interface for creation IOC container providers (wrappers) for IOC container frameworks.

Using `DIContainer.Current` and respective container provider you can switch between any IOC container without rewriting your code and IOC container behavior change.
Also as a centralized IOC container you can use it for building, for example, some framework which needs to use constructor injection and at the same time use it by that framework user (example using it in framework: [registration](https://github.com/SimplifyNet/Simplify.Web/blob/master/src/Simplify.Web/Bootstrapper/BaseBootstrapper.cs), [resolving with lifetime scope](https://github.com/SimplifyNet/AcspNet/blob/master/src/AcspNet/Owin/AcspNetOwinMiddleware.cs)).

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI/)

By default `DIContainer.Current` initialized with [`DryIocDIProvider`](https://github.com/SimplifyNet/Simplify/tree/master/src/Simplify.DI/Provider.DryIoc) container provider ([DryIOC](https://bitbucket.org/dadhi/dryioc)).

Another container providers available:
* [Simplify.DI.Provider.SimpleInjector](https://github.com/SimplifyNet/Simplify/tree/master/src/Simplify.DI.Provider.SimpleInjector) ([SimpleInjector](https://simpleinjector.codeplex.com/)), Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI.Provider.SimpleInjector/)
* [Simplify.DI.Provider.CastleWindsor](https://github.com/SimplifyNet/Simplify/tree/master/src/Simplify.DI.Provider.CastleWindsor) ([CastleWindsor](http://www.castleproject.org/projects/windsor/)), Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI.Provider.CastleWindsor/)
* [Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection](https://github.com/SimplifyNet/Simplify/tree/master/src/Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection) ([Dependency injection in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)), Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection/)
* [Simplify.DI.Provider.Autofac](https://github.com/SimplifyNet/Simplify/tree/master/src/Simplify.DI.Provider.Autofac) ([Autofac](https://simpleinjector.codeplex.com/)), Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI.Provider.Autofac/)

Please create an issue, if you want another container provider.

Main IOC container interface is [IDIContainerProvider](https://github.com/SimplifyNet/Simplify/blob/master/src/Simplify.DI/IDIContainerProvider.cs)

## Examples

### Entities

```csharp
public interface IFoo
{
}

public class Foo : IFoo
{
    public Foo(IBar bar)
    {
    }
}

public class Foo2 : IFoo
{
    public Foo2(IBar bar, string someParameter)
    {
    }
}

public interface IBar
{
}

public class Bar : IBar
{
}

public class Bar2 : IBar
{
    public Bar2(string someParameter)
    {
    }
}
```

### Registration

```csharp
// Simple registration
DIContainer.Current.Register<IBar, Bar>()
    .Register<IFoo, Foo>();

// Registration with delegate
DIContainer.Current.Register<IBar>(p => new Bar2("test"));

// Registration with delegate and type resolve
DIContainer.Current.Register<IFoo>(p => new Foo2(p.Resolve<IBar>(), "test"));
```

### Resolve

```csharp
var myObj = DIContainer.Current.Resolve<IBar>();
```

### Verification

Container verification is a process of building registered objects graph and checking what all required types are present in a container and there is no registrations lifetime mismatches

```csharp
DIContainer.Current.Verify();
```

In case of any container mismatches an exception will be thrown, exact type of the exception and messages will depend on current container provider

## Scopes

3 type of scopes available:

* PerLifetimeScope (default scope) - only one instance of the same type will be created inside opened scope
* Singleton - only one instance will be created per container
* Transient - new instance will be created on every Resolve request

### Using PerLifetimeScope scope

#### Lifetime scope registration

```csharp
// Simple registration
DIContainer.Current.Register<IBar, Bar>(LifetimeType.PerLifetimeScope);

// Any dependency while registration with delegate should be resolved with delegate parameter `p`, it is current scope resolve provider.
DIContainer.Current.Register<IFoo>(p => new Foo2(p.Resolve<IBar>(), "Test"), LifetimeType.PerLifetimeScope);
```

#### Lifetime scope usage

```csharp
// Note, what scope.Container actually it is the same container as DIContainer.Current, for example, if using SimpleInjector, but with DryIoc it will be child container.
using (var scope = DIContainer.Current.BeginLifetimeScope())
{
    var myObject = scope.Resolver.Resolve<IFoo>();
}
```

## Registration specific to IOC container

You can use any IOC container to directly register types or perform specific actions, for example, with Simple Injector:

### With direct container registration

```csharp
var provider = new SimpleInjectorDIProvider();
DIContainer.Current = provider;

provider.Container.RegisterSingleton<IFoo>();
...

```

### Standard registrations with SimpleInjector container verification example

```csharp
var provider = new SimpleInjectorDIProvider();
DIContainer.Current = provider;

...
DIContainer.Current.Register<IBar, Bar>();
...

provider.Container.Verify();
```

## Fluent interfaces example

```csharp
public static class Program
{
    public static void Main(string[] args)
    {
        var provider = new DryIocDIProvider();

        provider.RegisterAll()
            .Verify();

        using var scope = provider.BeginLifetimeScope();

        scope.Resolver.Resolve<IMyService1>().DoWork();
    }

    private static IDIContainerProvider RegisterAll(this IDIContainerProvider provider)
    {
        provider.RegisterServicesGroup1()
            .RegisterServicesGroup2();

        return provider;
    }

    private static IDIRegistrator RegisterServicesGroup1(this IDIRegistrator registrator) => registrator
            .Register<IMyService1, MyService1>()
            .Register<IMyService2>(r => new MyService2("string parameter example"))
            .Register<IMyService3>(r => new MyService3(r.Resolve<IMyService2>()));

    private static IDIRegistrator RegisterServicesGroup2(this IDIRegistrator registrator) => registrator
            .Register<IMySettings, MySettings>(LifetimeType.Singleton)
            .Register<IUsersRepository, UsersRepository>()
            .Register<IGroupsRepository, GroupsRepository>();

}
```

## Special integrations

* [How to Use Simplify.DI in WCF services](https://github.com/SimplifyNet/Simplify/wiki/Simplify.DI.Wcf)

* [How to replace 'Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection' internal container with container from AspNetCore application](https://github.com/SimplifyNet/Simplify/wiki/Simplify.DI.Microsoft.AspNetCore) (This allows us to perform registrations via Simplify.DI keeping original container in AspNetCore application)
