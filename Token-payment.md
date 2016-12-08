Create an intent for the Payment Activity with the required extras (the details in the following snippet are dummy data – use the data for your account instead):
```
var tokenPaymentModel = new TokenPaymentModel
{
    //the value of the payment
    Amount = 1.01m,
    Currency = "GBP",

    // the card details
    CardToken = "xiuhhg8ytbnaklc987622",
    CV2 = "452",

    // identify the recipient
    JudoId = "500017",

    // provide an identifier for your customer
    YourConsumerReference = "MyCustomer004",

    // provide an identifier for this payment
    YourPaymentReference = "Payment523515",
};

client.Payments.Create(tokenPaymentModel).ContinueWith(result =>
{
    var paymentResult = result.Result;

    if (paymentResult.Response.Result == "Success")
    {
        Console.WriteLine("Payment successful. Transaction Reference {0}", paymentResult.Response.ReceiptId);
    }

});
```