# Simplify.Mail Documentation

Provides `IMailSender` interface and `MailSender` implementation for simple email sending.

> Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Mail/)

## Quick Start Usage

`MailSender.Default` ambient context provides the default mail sender.

By default, it initializes from `App.config` or `Web.config` file with three required settings:

```xml
<?xml version="1.0"?>

<configuration>
	<configSections>
		<section name="MailSenderSettings" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089" />
	</configSections>

	<MailSenderSettings>
		<add key="SmtpServerAddress" value="server name or IP address"/>
		<add key="SmtpUserName" value="user name"/>
		<add key="SmtpUserPassword" value="password"/>
	</MailSenderSettings>
</configuration>
```

### Simple mail sending example

```csharp
MailSender.Default.Send("mymail@somedomain.com", "mailrecipient@somedomain.com", "Mail subject!", "Mail message, can be a full HTML page");
```

## Anti-Spam Filter

Mail sender includes an anti-spam message pool, which is ON by default, and the default pool message lifetime is 120 minutes.
Whenever a message is sent via `MailSender`, its body will be added to the anti-spam pool. If another message with the same body is sent within 120 minutes after the first message, it will not be sent. This is useful, for example, if you have a Windows service that processes tasks every minute and starts throwing the same exceptions repeatedly. The `MailSender` will prevent it from spamming.

The anti-spam pool can be turned off via configuration.

You can specify a separate body for anti-spam pool checking, excluding dynamic information like timestamps. For example:

```csharp
var message = "Some problem occurred at: ";
MailSender.Default.Send("mymail@somedomain.com", "mailrecipient@somedomain.com", "Some problem occurred at: ", message + DateTime.Now, message);
```

## Multiple Recipients, Carbon Copy Recipients, and Attachments

```csharp
MailSender.Default.Send("mymail@somedomain.com", new List<string> { "address1@somedomain.com", "address2@somedomain.com" }, new List<string> { "address3@somedomain.com", "address4@somedomain.com" },
			"Mail subject!", "Mail message, can be a full HTML page", null,
			new Attachment(ms, "Attachment title.xls", "application/vnd.ms-excel"));
```

## Send Message to Recipients Separately

```csharp
MailSender.Default.SendSeparately("mymail@somedomain.com", new List<string> { "address1@somedomain.com", "address2@somedomain.com" }, "Mail subject!", "Mail message, can be a full HTML page");
```

## Custom/Manual Initialization

### Specifying Settings Section in Config File

```csharp
MailSender(string configurationSectionName = "MailSenderSettings")
```

### Passing Custom Parameters

```csharp
MailSender(string smtpServerAddress, int smtpServerPortNumber, string smtpUserName, string smtpUserPassword,
    bool enableSsl = false, bool antiSpamMessagesPoolOn = true, int antiSpamPoolMessageLifeTime = 120)
```

### Passing `IMailSenderSettings` with Any Implementation

```csharp
MailSender(IMailSenderSettings mailSenderSettings)
```

### Instantiating with the `Microsoft.Extensions.Configuration` `IConfiguration` Implementation

```csharp
public MailSender(IConfiguration configuration, string configurationSectionName = "MailSenderSettings")
```

#### `appsettings.json` Example

```json
{
    "MailSenderSettings":
    {
        "SmtpServerAddress": "server name or IP address",
        "SmtpUserName": "user name",
        "SmtpUserPassword": "password"
    }
}
```

## All Available Options Example

```xml
<?xml version="1.0"?>

<configuration>
    <configSections>
      <section name="MailSenderSettings" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089" />
   </configSections>

    <MailSenderSettings>
        <add key="SmtpServerAddress" value="server name or IP address"/>
        <add key="SmtpUserName" value="user name"/>
        <add key="SmtpUserPassword" value="password"/>

        <!-- Setting SMTP server port address, default value is 25 -->
        <add key="SmtpServerPortNumber" value="25"/>

        <!-- Turn on and off anti-spam message pool, by default pool is on -->
        <add key="AntiSpamMessagesPoolOn" value="true"/>

        <!-- Setting anti-spam pool message lifetime (minutes), default value is 120 -->
        <add key="AntiSpamPoolMessageLifeTime" value="120"/>

        <!-- Enables SSL for connection (default value is: false) -->
        <add key="EnableSsl" value="true"/>
    </MailSenderSettings>
</configuration>
```
