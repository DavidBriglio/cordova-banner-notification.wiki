# Displaying Notification

To display the notification, the 'show' method must be called. This method takes one object as a parameter.

```javascript
cordova.plugins.notification.banner.show(/*object*/);
```

The object must be structured with the following arguments:

|Parameter|Type|Description|Optional|
|----|----|----|----|
|message|String|The string that will be displayed on the banner. If it is too long to fit on the screen, the banner will scroll to display the entire message.|N|
|duration|Float|The number of seconds that the banner should display for. If omitted the default is 3.0s|Y|
|style|String|The style size of the banner. If set to 'small' it will occupy the iOS notification bar area, or if not 'small' a larger banner comparable to the local notification pop-up.|Y|
