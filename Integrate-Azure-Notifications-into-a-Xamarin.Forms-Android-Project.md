This wiki documents how to set up push notifications using Azure Notification Hub with a Xamarin.Forms Android project. 

First, the underlying architecture follows this diagram (from [Xamarin](https://developer.xamarin.com/guides/xamarin-forms/cloud-services/push-notifications/azure/))

![](https://developer.xamarin.com/guides/xamarin-forms/cloud-services/push-notifications/azure/Images/notification-hub-large.png)

There is a middle step where Azure Notification Hub communicates with the native Push Notification Service (PNS), which for Android is the Firebase Messaging service. Follow [this guide](https://www.youtube.com/watch?v=le2lDY22xwM) for setup steps on Azure and Google Firebase Cloud Messaging (FCM). In order to get this working, you will need to:
- set up an Azure Notification Hubs service and namespace (requires Microsoft Azure account and payment method)
- set up a Google FCM project within a Google application. 

Once you have these pieces, you can begin to configure your Xamarin.Android project. Following [this guide](https://developer.xamarin.com/guides/xamarin-forms/cloud-services/push-notifications/azure/) and the video linked above, you need to:
- install the required Nuget packages
- add the google-services.json to your project and configure it to use the GoogleServices config during build
- add a `FirebaseIIDService.cs` to register devices
- add a `FirebaseMessagingService.cs` to handle incoming messages

From this point, the guides advise you to set up a backend project in order to test the notifications. If you don't want to make this leap yet and would rather just test that the Notification works locally, you can use the Notification Hubs [REST API](https://msdn.microsoft.com/en-us/library/azure/mt608572.aspx). The steps to test via REST API are as follows:
- generate a SAS token for use with Notification Hub
- get the device handle 
- send a configured POST request.

You can follow [this documentation](https://docs.microsoft.com/en-us/rest/api/eventhub/generate-sas-token) to generate the SAS token. For my requirements, all I needed to do was create a unit test that generates the SAS token, then plug that into the REST client (Google Postman). Next, start up the emulator and grab the device handle (you can print this to console once generated).

Here is a sample POST request with the configured headers:

![](https://user-images.githubusercontent.com/9642167/36614547-1505e58e-18ab-11e8-8ba6-8c581d32c95a.png)

Where the body is as follows:

```
{ "collapse_key": "score_update",
  "time_to_live": 108,
  "delay_while_idle": true,
  "notification": {
	"body":"Test Notification from the Hub",
	"title":"Test"
  },
  "data": {
    "score": "4x8",
    "time": "15:22.2342"
  }
```
The important part is the `notification`, where the body is what is read in for my emulator. You can also send some data and other tags following the Google Cloud Messaging API. 
Here is the notification received locally:
```
From: 470815093032
02-27 14:33:58.741 I/mono-stdout(23699): From: 470815093032Notification Message Body: Test Notification from the Hub

02-27 14:33:58.742 I/mono-stdout(23699): Notification Message Body: Test Notification from the Hub
```
NOTES:
- I make sure to refresh device handles every time the app is deployed locally for debugging. 
- I make sure to check that GooglePlay Services are available before attempting to register a device with Firebase.

CODE:
[Firebase Code](https://github.com/predictive-technology-laboratory/sensus/commit/35e5f7627506b8b6a2a471b667f26fdde766ff87)
- test if google play services available
- register devices with FirebaseIIDService
- handle incoming messages with FirebaseMessagingService
- IMPORTANT: requires configuration steps
