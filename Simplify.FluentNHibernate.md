# Simplify.FluentNHibernate Documentation

Provides:

* `FluentConfiguration` class extensions which allow you to easily configure your database connection.
* NHibernate `ISession` extensions which allow you to write queries with lambda expressions.
* `FluentConfiguration` extensions for schema management (`ExportSchema`, `UpdateSchema`).

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.FluentNHibernate/)

## Quick Start Example

### Configuration through `Microsoft.Extensions.Configuration`

#### Session factory setup

```csharp
namespace MyApp.Database
{
        public class MyDbSessionFactoryBuilder
        {
                private readonly ISessionFactory _instance;

                public ISessionFactory Instance => _instance;

                public MyDbSessionFactoryBuilder(IConfiguration cfg, string configSectionName = "MyDatabaseConnectionSettings")
                {
                        var configuration = Fluently.Configure();
                        configuration.InitializeFromConfigMsSql(cfg, configSectionName);
                        configuration.AddMappingsFromAssemblyOf<MyDbSessionFactoryBuilder>();
                        _instance = configuration.BuildSessionFactory();
                }
        }
}
```

#### `IConfiguration` settings example based on `appsettings.json`

```json
{
    "MyDatabaseConnectionSettings":
    {
        "ServerName": "Server name",
        "DataBaseName": "database name",
        "UserName": "user name",
        "UserPassword": "password"
    }
}
```

### Configuration through *.config files

#### Session factory setup

```csharp
namespace MyApp.Database
{
        public class MyDbSessionFactoryBuilder
        {
                private readonly ISessionFactory _instance;

                public ISessionFactory Instance => _instance;

                public MyDbSessionFactoryBuilder(string configSectionName = "MyDatabaseConnectionSettings")
                {
                        var configuration = Fluently.Configure();
                        configuration.InitializeFromConfigMsSql(configSectionName);
                        configuration.AddMappingsFromAssemblyOf<MyDbSessionFactoryBuilder>();
                        _instance = configuration.BuildSessionFactory();
                }
        }
}
```

#### Configuration file

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
        <configSections>
                <section name="MyDatabaseConnectionSettings" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089" />
        </configSections>

        <MyDatabaseConnectionSettings>
                <add key="ServerName" value="Server name" />
                <add key="DataBaseName" value="database name" />
                <add key="UserName" value="user name" />
                <add key="UserPassword" value="password" />
        </MyDatabaseConnectionSettings>
</configuration>
```

## FluentNHibernate quick setup variants

| Database type | Method | Comment |
| :----- | :----- |:----- |
| Microsoft SQL Server | InitializeFromConfigMsSql | Connection using `System.Data.SqlClient` (`System.Data` under .NET framework) managed driver |
| Microsoft SQL Server | InitializeFromConfigMsSqlMicrosoftDriver | Connection using `Microsoft.Data.SqlClient` managed driver (supports `Encrypt`/`TrustServerCertificate` settings) |
| MySQL | InitializeFromConfigMySql | Connection using `MySql.Data` managed driver |
| PostgreSQL | InitializeFromConfigPostgreSql | Connection using `Npgsql` managed driver |
| Oracle | InitializeFromConfigOracleOdpNet | Connection using `Oracle.ManagedDataAccess` managed driver (_recommended for Oracle_) |
| Oracle | InitializeFromConfigOracleOdpNetNative | Connection using `odp.net.x86` or `odp.net.x64` unmanaged drivers |
| Oracle | InitializeFromConfigOracleClient | Connection using `Oracle.DataAccess.x86` or `Oracle.DataAccess.x64` unmanaged drivers |
| SQLite | InitializeFromConfigSqLite | Connection using `System.Data.SQLite` managed driver |
| SQLite | InitializeFromConfigSqLiteInMemory | Connection using `System.Data.SQLite` managed driver using in-memory database |

## Additional configuration options

| Option Name | Type | Description |
| :----- | :----- | :-----  |
| Port | int | Database port number |
| Encrypt | bool | Whether the connection should be encrypted (supported by `InitializeFromConfigMsSqlMicrosoftDriver`) |
| TrustServerCertificate | bool | Whether to trust the server certificate without validation (supported by `InitializeFromConfigMsSqlMicrosoftDriver`) |
| ShowSql | bool | Executed SQL queries can be displayed (in the output specified in the `ShowSqlOutputType` parameter) by setting `ShowSql` option, default value is `false` |
| ShowSqlOutputType | ShowSqlOutputType | Sets the executed SQL commands output type. Possible values: `Console`, `Trace`. Default value is: `Console` |

## Custom NHibernate configuration

Can be specified via lambda extension, for example, a custom dialect:

```csharp
configuration.InitializeFromConfigMsSql(configSectionName, c => c.Dialect<MsSql2012Dialect>());
```

## Session lambda extensions for data retrieval

### Example

```csharp
var user = session.GetSingleObject(x => x.Name == "FooName");
var users = session.GetList(x => x.Name.StartsWith("A"));
```

## More examples [here](https://github.com/SimplifyNet/Simplify/tree/master/src/Examples)
