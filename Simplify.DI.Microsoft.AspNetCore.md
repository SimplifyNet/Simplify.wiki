# How to replace 'Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection' internal container with container from AspNetCore application

	This allows us to perform registrations via Simplify.DI keeping original container in AspNetCore application

Install [Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection](https://www.nuget.org/packages/Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection/) nuget package

In your `Startup.cs` add this method

```cs
public IServiceProvider ConfigureServices(IServiceCollection services)
{
    var provider = new MicrosoftDependencyInjectionDIProvider { Services = services };

    DIContainer.Current = provider;

    // Your registrations here (both via services or DIContainer.Current.Register)

    return provider.ServiceProvider;
}
```

or


```cs
public void ConfigureServices(IServiceCollection services)
{
    var provider = new MicrosoftDependencyInjectionDIProvider { Services = services };

    DIContainer.Current = provider;

    // Your registrations here (both via services or DIContainer.Current.Register)
}
```
