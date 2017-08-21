Create an intent for the Refund Activity with the required extras (the details in the following snippet are dummy data – use the data for your account instead):
```csharp
var refundModel = new RefundModel
{
    ReceiptId = receipt1.ReceiptId,

    //the value of the payment
    Amount = 1.01m,
};

var response = await client.Refunds.Create(refundModel);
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