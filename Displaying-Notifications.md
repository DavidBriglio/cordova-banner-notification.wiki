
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
|animationIn|String|The animation that will be performed by the banner to insert itself onto the screen. Options are: 'top', 'bottom', 'left', 'right'. These are the directions that the banner will appear from. The default if omitted is 'top'.|Y|
|animationOut|String|Identical to 'animationIn' but for when the banner leaves the screen. The default is also 'top'.|Y|
|backcolor|Object|An object that is structured with parameters 'red', 'green', and 'blue' on a scale of 0-255. This will set the banner colour. If omitted the colour will be taken from the notification area colour.|Y|
|textcolor|Object|Identical to the backcolor, but for the text colour. If omitted the default is white.|Y|


backcolor/textcolor object structure:
```javascript
{
  alpha:255,
  red:255,
  green:255,
  blue:255
}

/*
If any of these values are omitted, they are defaulted to the following values:
backcolor:
  alpha:255
  red:0
  green:0
  blue:0

textcolor:
  alpha:255
  red:255
  green:255
  blue:255

*NOTE: Currently multiple banners can be displayed at once, meaning they 
       will be shown on top of one another. When adding an alpha value to 
       the banner, this may show other banners coming in/out on top/below
       the current one.
*/
```

## Examples

```javascript

//This will display a default notification with white text
cordova.plugins.notification.banner.show({
  message:"New Notification"
});

//Displays a default notification with the duration of 5.5 seconds
cordova.plugins.notification.banner.show({
  message:"New Notification",
  duration:5.5
});

//Setting the colour of the banner to R255,B50,G0,A100
cordova.plugins.notification.banner.show({
  message:"New Notification",
  backcolor:{
    red:255,
    blue:50,
    alpha:100
  }
});

//Setting the colour of the text to black (A255)
cordova.plugins.notification.banner.show({
  message:"New Notification",
  textcolor:{
    //alpha:255, //default value
    red:0,
    blue:0,
    green:0
  }
});

//Having a small banner appear from the left, and leave towards the top
cordova.plugins.notification.banner.show({
  message:"New Notification",
  style:"small",
  animationIn:"left"
});

//Having a banner appear from the left, and leave to the right
cordova.plugins.notification.banner.show({
  message:"New Notification",
  animationIn:"left",
  animationOut:"right"
});

```