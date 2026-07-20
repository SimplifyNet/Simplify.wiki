# Simplify.Mail Documentation

Provides `IMailSender` interface and `MailSender` implementation for simple e-mail sending.

Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.Mail/)

## Quick Start Usage

```json
{
    "MailSenderSettings": {
        "SmtpServerAddress": "server name or ip address",
        "SmtpUserName": "user name",
        "SmtpUserPassword": "user password"
    }
}
```

### Simple mail sending example

```csharp

var config = new ConfigurationBuilder()
			.AddJsonFile("appsettings.json")
			.Build();

new MailSender(config).Send("mymail@somedomain.com", "mailrecepient@somedomain.com", "Mail subject!", "Mail message, can be full HTML page");
```

## Anti-Spam filter

Mail sender includes anti-spam message pool, which is ON by default and default pool message life time is 125 min.
Whenever message is sending via `MailSender`, it's body will be added to anti-spam pool. At the next time, when another message with the same body is sent in next 125 minutes after first message is sent then the message will not be sent. It is useful, for example, if you have some windows service, which is doing some processing every minute and so on, and it is started to throwing same exceptions every minute, then the `MailSender` will prevent it from spamming.
Anti-spam pool can be turned off via configuration.

The pool has a configurable maximum item limit (default 10 000) to prevent memory exhaustion. When the limit is reached, the oldest entries are evicted automatically.

You can replace the default pool implementation globally:

```csharp
MailSender.DefaultAntiSpamPool = new AntiSpamPool(maxItems: 5000);
```

You can specify body for anti-spam pool checking separately from mail message body. For example, if you have some "current time" information in your body, which will be changing every time message sends, and anyway your want to use anti-spam pool, then you can provide that message body without time information as separated parameter, for example:

```csharp
var message = "Some problem was happened at: ";
mailSender.Send("mymail@somedomain.com", "mailrecepient@somedomain.com", "Some problem was happened at: ", message + DateTime.Now, message);
```

## Multiple recipients, carbon copy recipients, BCC recipients and attachments

Attachments are passed as `MimeKit.MimeEntity` instances (e.g. `MimePart`):

```csharp
using MimeKit;

var attachment = new MimePart("application", "vnd.ms-excel")
{
	Content = new MimeContent(ms),
	FileName = "Attachement title.xls"
};

mailSender.Send("mymail@somedomain.com",
	new List<string> { "address1@somedomain.com", "address2@somedomain.com" },
	new List<string> { "address3@somedomain.com", "address4@somedomain.com" },
	"Mail subject!", "Mail message, can be full HTML page",
	bodyForAntiSpam: null,
	bccAddresses: new List<string> { "bcc@somedomain.com" },
	attachment);
```

## Send message to recipients separately

```csharp
mailSender.SendSeparately("mymail@somedomain.com", new List<string> { "address1@somedomain.com", "address2@somedomain.com" }, "Mail subject!", "Mail message, can be full HTML page");
```

## All available options example

```json
{
    "MailSenderSettings": {
      "SmtpServerAddress": "server name or ip address",
      "SmtpUserName": "user name",
      "SmtpUserPassword": "user password",
      "SmtpServerPortNumber": "25",
      "AntiSpamMessagesPoolOn": "true",
      "AntiSpamPoolMessageLifeTime": "120",
      "EnableSsl": "true",
      "SecureSocketOptions": "None"
    }
}
```

## Connection Security

The SMTP connection security is controlled by two settings:

| Setting | Type | Description |
|---|---|---|
| `EnableSsl` | `bool` | When `true`, requires TLS via STARTTLS. When `false` (default), uses opportunistic STARTTLS (`StartTlsWhenAvailable`). |
| `SecureSocketOptions` | `string?` | Explicitly sets MailKit's `SecureSocketOptions`. When present, overrides `EnableSsl`. |

### SecureSocketOptions values

| Value | Behavior |
|---|---|
| `None` | No encryption — explicit non-TLS connection |
| `Auto` | Automatically selects the most secure option |
| `SslOnConnect` | TLS immediately on connect (port 465) |
| `StartTls` | Requires TLS via STARTTLS |
| `StartTlsWhenAvailable` | Opportunistic STARTTLS (default fallback) |

### Examples

**Explicit non-TLS (no encryption at all):**

```json
{
  "MailSenderSettings": {
    "SmtpServerAddress": "localhost",
    "SmtpServerPortNumber": 25,
    "SecureSocketOptions": "None"
  }
}
```

**Explicit non-TLS via constructor:**

```csharp
new MailSender("localhost", 25, null, null, secureSocketOptions: SecureSocketOptions.None);
```

**Implicit TLS on port 465:**

```json
{
  "MailSenderSettings": {
    "SmtpServerAddress": "smtp.example.com",
    "SmtpServerPortNumber": 465,
    "SecureSocketOptions": "SslOnConnect"
  }
}
```

> **Note:** `SecureSocketOptions` completely replaces the `EnableSsl` logic when set. When it is `null` (not configured), the legacy `EnableSsl` boolean determines the behavior.

## Thread safety

`MailSender` is thread-safe. SMTP client access is serialized with a `SemaphoreSlim`, allowing safe singleton registration. The anti-spam pool uses its own lock for cross-instance deduplication.

## Migration Notes from v1 to v2

### Breaking Changes

- Attachment[] → MimeEntity[] parameters
- MailMessage → MimeMessage parameters
- Async methods now have optional CancellationToken parameters

### Example Migration

Before (System.Net.Mail):

```csharp
using System.Net.Mail;

var attachment = new Attachment("file.pdf");

sender.Send("from@example.com", "to@example.com", "Subject", "Body", null, attachment);
```

After (MailKit):

```csharp
using MimeKit;

var attachment = new MimePart("application", "pdf") {
	Content = new MimeContent(File.OpenRead("file.pdf")),
	FileName = "file.pdf"
};

sender.Send("from@example.com", "to@example.com", "Subject", "Body", null, attachment);
```
