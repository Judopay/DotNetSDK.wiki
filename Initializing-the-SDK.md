Start using Judopay’s .NET SDK by initializing the setup. Find your account’s API token and secret on the Dashboard and add them to your server side solution when invoking the JudoPaymentsFactory.Create method.
``` c#
var client = JudoPaymentsFactory.Create(JudoPayDotNet.Enums.JudoEnvironment.Sandbox, "YOUR_API_TOKEN", "YOUR_API_SECRET");
```
The default card networks supported by the SDK includes Visa, MasterCard, Maestro and AmEx.

**Note:** Processing transactions with AmEx cards requires that your account supports it as well. Please contact us first if you are planning to accept AmEx.

**Setting TLS**

Please ensure you have specified the TLS version at the startup of your app.

**Note:** Judopay only support TLS 1.2
``` c#
ServicePointManager.SecurityProtocol = SecurityProtocolType.Tls12;
```