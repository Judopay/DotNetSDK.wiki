Create an intent for a Payment with the required extras (the details in the following snippet are dummy data – use the data for your account instead):

To do additions payment you will need to use additions to create a one time token. This will be created on the client side and will need to be passed to your server in order to complete the payment.

You will need to populate the fields with your own.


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

var response = await client.Payments.Create(oneUseTokenModel);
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