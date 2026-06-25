# Simplify.Scheduler Documentation

_Same as [Simplify.WindowsServices](https://github.com/SimplifyNet/Simplify/wiki/Simplify.WindowsServices) library with removed `Windows Services` dependency and specifically made for console (docker) execution._

Provides `BasicScheduler`, `SingleTaskScheduler`, `MultitaskScheduler` classes for scheduling.

Allows you to simply create applications which can work on schedule. Every user class instance will be instantiated using [Simplify.DI](https://github.com/SimplifyNet/Simplify/wiki/Simplify.DI) IOC container which provides DI by default for your application.

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Scheduler)

## Principle of Work

To use Simplify.Scheduler, you must create a class with the `Run` method in it and pass this class to the handler as a type parameter. The `Run` method will be invoked by the handler class (the handler types are listed below). This method will be your execution process root. An instance of your class will be created using the IOC `Simplify.DI` container, so you can register any types that your class depends on through `DIContainer.Current`, and they will be automatically resolved.

`Run` method can be one of the following:

- Parameterless `Run()` method.
- `Run(string serviceName)` if you want to access a service name.
- `Run(IJobArgs args)` if you want to access a service name or startup parameters.

The `Run` method can be `void` or can return `Task` (can be used for async/await code).

## Quick Start

There is a templates package available at nuget.org for Simplify.Scheduler.

Install `Simplify.ProjectsTemplates` templates package:

```console
dotnet new -i Simplify.ProjectsTemplates
```

Create an initial Simplify.Scheduler-based project:

```console
dotnet new simplify.scheduler -n HelloWorld
```

## Types of Schedulers

### BasicScheduler

`BasicScheduler` class is best suited for services that run without timers, for example, a TCP server or client.

### SingleTaskScheduler

`SingleTaskScheduler` class is best suited to perform one task, which must be periodically started by a timer.

### MultitaskScheduler

`MultitaskScheduler` class is best suited for multiple task services.

This is the same as `SingleTaskScheduler` but allows you to specify multiple working classes/methods.
You can add multiple jobs with different timer intervals/crontab expressions.

You can use a single class with several methods, each specified method will be launched by the corresponding task (a new instance of the class will be created), or simply use several classes.

[MultitaskScheduler working example](https://github.com/SimplifyNet/Simplify/tree/master/src/Simplify.Scheduler.IntegrationTester)

## Setup a Job Schedule

You can specify timer intervals in seconds or just set the [Ncrontab](https://crontab.guru) expression for the timer.
If no settings are specified in the configuration, then the timer will be executed once every minute.
If both timer interval and crontab expression are specified in the config, then the crontab expression will be used instead.

Multiple crontab expressions can be specified, for example: `30 14 * * *|45 1 * * *|0 12 * * Mon`

The main way to set up a job is to pass configuration based on `Microsoft.Extensions.Configuration.IConfiguration`.

### Example

#### Program.cs

```csharp
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", false)
    .Build();

using(var handler = new SingleTaskScheduler<MyClass>(configuration))
    handler.Start();
```

#### appsettings.json

```json
{
    "JobSettings":
    {
        "CrontabExpression": "* * * * *",
        "ProcessingInterval": 30
    }
}
```

## Additional Settings

| Option                    | Default Value                                                | Description                                                                                                                                  |
| ------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| CleanupOnTaskFinish       | true                                                         | Execute GC.Collect(); after each "Run" method execution                                                                                      |
| MaximumParallelTasksCount | 1 (so only one task of the same job can exist at a time)     | The maximum allowed parallel tasks of the same job (a new task will be created in parallel if the previous task has not finished execution) |

## Global Exception Handling

`Simplify.Scheduler` can catch all exceptions thrown by user code.
To receive such an event, you should subscribe to the handler's `OnException` event.

```csharp
static void Main(string[] args)
{
    ...
    handler.OnException += OnException;
    ...
}

static void OnException(SchedulerExceptionArgs args)
{
    Console.Write(args.AppName);
    Console.Write(args.Exception.Message);
}
```

## Examples

### BasicScheduler

#### MyClass.cs

```csharp
public class MyClass
{
    public void Run()
    {
        // Some task
    }
}
```

#### Program.cs

```csharp
static void Main(string[] args)
{
    DIContainer.Current.Register<MyClass>();

    using(var scheduler = new BasicScheduler<MyClass>())
        scheduler.Start(args);
}
```

### SingleTaskScheduler

`SingleTaskScheduler<T>` requires an `IConfiguration` instance.

```csharp
static void Main(string[] args)
{
    DIContainer.Current.Register<MyClass>();

    var configuration = new ConfigurationBuilder()
        .AddJsonFile("appsettings.json", false)
        .Build();

    using(var scheduler = new SingleTaskScheduler<MyClass>(configuration))
        scheduler.Start(args);
}
```

### MultitaskScheduler

#### Program.cs

```csharp
static void Main(string[] args)
{
    // Registering in IOC container

    DIContainer.Current.Register<TaskProcessor1>();
    DIContainer.Current.Register<TaskProcessor2>();

   // Handler creation
    using(var handler = new MultitaskScheduler())
    {
        // Jobs addition

        // If configuration section is not specified then 'YourClassName + Settings' section name will be used
        handler.AddJob<TaskProcessor1>();

        // Manually specified section name and invoke method name
        handler.AddJob<TaskProcessor1>("TaskProcessor1SecondTaskSettings", "RunTask2");

        handler.AddJob<TaskProcessor2>();

        handler.Start(args);
    }
}
```

#### TaskProcessor1.cs

```csharp
public class TaskProcessor1
{
    public void Run()
    {
        Debug.WriteLine("TaskProcessor1 Run executed");
    }

    public void RunTask2()
    {
        Debug.WriteLine("TaskProcessor1 RunTask2 executed");
    }
}
```

#### TaskProcessor2.cs

```csharp
public class TaskProcessor2
{
    public void Run()
    {
        Debug.WriteLine("TaskProcessor2 Run executed");
    }
}
```

#### appsettings.json

```json
{
  "TaskProcessor1Settings": {
    "CrontabExpression": "*/2 * * * *"
  },
  "TaskProcessor1SecondTaskSettings": {
    "ProcessingInterval": 30
  },
  "TaskProcessor2Settings": {
    "ProcessingInterval": 45
  }
}
```
