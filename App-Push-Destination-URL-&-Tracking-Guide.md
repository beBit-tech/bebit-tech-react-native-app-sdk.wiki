## Purpose

To effectively track user behavior related to app push notifications, specific actions are required upon receiving app push data.

## For Version 1.1.5 or Higher
For version 1.1.5 and above, you can simply use the handleNotification method to track the click of the app push.

### Usage

Parameters

1. remoteMessage: the data of the push notification
2. isUserClicked: Wether to track this push notification

```javascript
OmniSegment.handleNotification(remoteMessage, true);
```

### Example

```javascript
// 設定背景開啟 app 監聽
messaging().onNotificationOpenedApp(
  (remoteMessage: FirebaseMessagingTypes.RemoteMessage) => {
    OmniSegment.handleNotification(remoteMessage, true);
    console.log("從背景開啟 app:", remoteMessage);
  }
);
```

## For Versions Below 1.1.5

For those versions below 1.1.5, for more detailed instructions, refer to the [App Push Destination URL & Tracking Guide](https://github.com/beBit-tech/omnisegment-api-docs/wiki/App-Push-Destination-URL-&-Tracking-Guide#app-push-tracking-guide).