
One of the key features of this plugin is the ability to handle banner clicks. This is done through a function listener system. Simply add a function to the listeners using ```cordova.plugins.notification.banner.addListener()```, and it will be called when the banner has been clicked.

Adding a function to the banner listeners:

```javascript
cordova.plugins.notification.banner.addListener(functon(banner){
  alert(JSON.stringify(data));
});
```

In the example above, a listener function is inserted into the banner listeners that will alert the contents of the banner when it has been clicked.

## What is passed into the listener function when clicked?

The entire object that was passed to ```cordova.plugins.notification.show()``` will be passed back into the listener. This means that you can add fields not required by the plugin to be used in your custom handler.

For example:

```javascript
cordova.plugins.notification.addListener(function(banner){
  
  switch(banner.customId){
    case 20:
      alert("20!");
      break;
    default:
      alert("Not 20!");
  }

});

cordova.plugins.notification.banner.show({
  message:"Message Notification",
  customId:20
});
```
In the above scenario, the banner that will be shown with the ```customId``` with value 20 will show the corresponding alert. This is not only limited to basic types, but can support arrays and objects too:

```javascript
cordova.plugins.notification.banner.show({
  message:"Message Notification",
  data:{
    customId:50,
    myString:"Hello"
  }
});
```

## Removing Listeners

All listeners can be removed by calling the remove function:

```javascript
cordova.plugins.notification.banner.removeListeners();
```