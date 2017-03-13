The Judopay platform uses a unique Device ID to identify a mobile device for real-time fraud prevention.

When a user of your mobile app performs an action that triggers a payment on your backend, you should gather the Device ID from the mobile device and send it to your backend to include with the payment request to Judopay. This guide explains the steps.

1. Depending on your mobile app, follow the getting started guide for integrating DeviceDNA for [iOS](https://github.com/Judopay/DeviceDNA-iOS#devicedna) or [Android](https://github.com/Judopay/Genome-Sample-Android#genome-sample-android---).

2. With the `deviceIdentifier`, `key` and `value` returned, send these values up to your API.

3. Include the DeviceDNA fields in the `clientDetails` model when performing a payment