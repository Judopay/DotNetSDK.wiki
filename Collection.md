Create an intent for the Payment Activity with the required extras (the details in the following snippet are dummy data – use the data for your account instead):
```
var collectionModel= new CollectionModel
{
    //the receipt of the original payment
    ReceiptID = 8654215,

    // the amount to be collected
    Amount = 12.25m

    // provide an identifier for this payment
    YourPaymentReference = "Payment523515",
};

client.Payments.Create(collectionModel).ContinueWith(result =>
{
    var paymentResult = result.Result;

    if (paymentResult.Response.Result == "Success")
    {
        Console.WriteLine("Payment successful. Transaction Reference {0}", paymentResult.Response.ReceiptId);
    }

});
```