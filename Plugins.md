### HelloWorldPlugin example

In this example we'll create a plugin which adds a link to the left menu of the viewer and displays an alert box when clicked. Our alert box will also contain the viewers id to give you a feel for accessing the API. Don't worry if you don't understand what's happening at first, it will make more sense as you read on. 

`HelloWorldPlugin.js`
```js
class HelloWorldPlugin extends RV.Plugins.MenuItem {
  init (alertText) {
     // replace the {0} in our string with the viewers id
     this.alertText = alertText.format(this.api.appInfo.id);
  }
  // set the link text that will appear in the left side menu
  get name () {
    return 'Hello World Button';
  }
  // show the alert when the link is clicked
  get action () {
    return () => alert(this.alertText);
  }
}
```

We create a class named `HelloWorldPlugin` and extend it with `RV.Plugins.MenuItem`. MenuItem is a core plugin which is required to create a link in the left side menu. 