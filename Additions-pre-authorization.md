Create an intent for a pre-authorization with the required extras (the details in the following snippet are dummy data – use the data for your account instead):

To do additions pre-authorization you will need to use [additions](https://github.com/Judopay/Judopay-Additions) to create a one time token. This will be created on the client side and will need to be passed to your server in order to complete the preauth.

```csharp
var oneUseTokenModel = new OneTimePaymentModel
{
    //the value of the payment
    Amount = 1.01m,
    Currency = "GBP",

    // the one use token created by additions
    OneUseToken = oneUseToken,

    // identify the recipient
    JudoId = YOUR_JUDO_ID,

    // provide an identifier for your customer
    YourConsumerReference = yourConsumerReference,
};

var response = await client.PreAuths.Create(oneUseTokenModel);
if (response.HasError)
{
    // Your error handling should go here.
    // You can see more detailed about the error by looking at response.Error
}

var receipt = response.Response as PaymentReceiptModel;
if (receipt != null)
{
    // Deal with a successful payment.
    Console.WriteLine("Payment successful. Transaction Reference {0}", receipt.ReceiptId);
}
```