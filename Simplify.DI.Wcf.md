# Simplify.DI.Wcf Documentation

Provides the ability to use Simplify.DI as an IOC container for WCF services.

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI.Wcf/)

### Adding Simplify.DI.Wcf to the WCF pipeline

To use Simplify.DI.Wcf, add `Factory="Simplify.DI.Wcf.SimplifyServiceHostFactory"` to your WCF service `.svc` file.

#### Service.svc file example:

```aspx-cs
<%@ ServiceHost Language="C#" Debug="true" Service="MyNamespace.Service"
CodeBehind="Service.svc.cs" Factory="Simplify.DI.Wcf.SimplifyServiceHostFactory" %>
```

### IOC registrations

Simplify.DI registrations should be done via the `global.asax.cs` file (create `Global.asax` and `Global.asax.cs` files if they don't exist).

#### Examples

##### Global.asax

```aspx-cs
<%@ Application Codebehind="Global.asax.cs" Inherits="MyService.Global" Language="C#" %>
```

##### Global.asax.cs

```csharp
using System;
using Simplify.DI;

namespace MyService
{
    public class Global : System.Web.HttpApplication
    {
        protected void Application_Start(object sender, EventArgs e)
        {
            DIContainer.Current.Register<ISomeInterface, SomeClass>();
        }
    }
}
```

### Usage example

You can then use DI for your service class:

##### IService.cs

```csharp
using System.ServiceModel;

namespace MyService
{
    [ServiceContract]
    public interface IService
    {
        [OperationContract]
        void MyMethod();
    }
}
```

##### Service.svc.cs

```csharp
using System;

namespace MyService
{
    public class Service : IService
    {
        public Service(ISomeInterface dependency)
        {
        }

        public void MyMethod()
        {
        }
    }
}
```
