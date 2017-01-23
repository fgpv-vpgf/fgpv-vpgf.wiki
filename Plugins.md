Plugins are exactly what they sound like, they add or modify viewer functionality. On a high level there are three kinds of plugins:
- [[Core Plugins]] can be used immediately to modify the viewer. They are created and maintained by us, and come bundled with the viewer code so no additional files need to be loaded.
- [[External Plugins]] can be third party plugins or ones you create yourself. You'll need to ensure these plugins are loaded along with the map, usually in an external file. Some external plugins are created and maintained by us. 
- [[Base Plugins]] are the same as `core` plugins except they are more 'abstract'. For example, `MenuItem` is a `base` plugin that lets you create a menu link. They don't do anything useful right off the bat like a `core` or `external` plugin, but they contain all the code needed to make one. In fact, all plugins must extend a base plugin.

### Registering a plugin 

A plugin is registered to a specific viewer instance. If there is more than one viewer on the page with each one needing a specific plugin, you'll need to register a plugin for every viewer instance. Registering a plugin can be done like this:

```js
RV.ready(function() {
  RV.getMap('fgp').registerPlugin(HelloWorldPlugin, 'The viewer id is {0}');
});
```

We wait for the viewer to load with `RV.ready`, and once its ready we call `registerPlugin` on the viewer instance. We pass the plugin class reference as the first parameter. Note that we do not instantiate the plugin here, the viewer will do this for us. We can also pass zero or more other parameters, these will be passed to our plugins `init` method untouched.

### HelloWorldPlugin example

In this example we'll create a plugin which adds a link to the left menu of the viewer and displays an alert box when clicked. Our alert box will also contain the viewers id to give you a feel for accessing the API. Don't worry if you don't understand what's happening at first, it will make more sense as you read on. 

```js
>> HelloWorldPlugin.js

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

`class HelloWorldPlugin extends RV.Plugins.MenuItem`

We create a class named `HelloWorldPlugin`. More importantly, we extend it with `RV.Plugins.MenuItem`. This tells the viewer that our plugin will be creating a link in the left side menu. Now we just need to override some default properties of `MenuItem` so that it does what we want, an alert box!

`init (alertText) {`

The `init` method is special to all plugin types in that it is called when the plugin is initialized by the viewer. This is where we can add code that we want executed on plugin startup. We can add any number of parameters here, you'll see in a bit that we define the value of these parameters when we register the plugin.

`this.alertText = alertText.format(this.api.appInfo.id);`

This is easy. We're just setting a property of this class, namely `alertText` to whatever we pass in when we register the plugin. We only twist, we replace an occurance of '{0}' in our passed string with the viewers id. The viewers api is available via `this.api`, and in this case `appInfo.id` contains the viewer id.

`get name () {`

The name property is unique to MenuItems - it's the text that appears in the link. We simply return the string 'Hello World Button'.

`get action () {`

Similar to the `name` property, `action` is also unique to MenuItems. We return a function which gets executed whenever someone clicks on our link. This is where we add the alert box and populate it with the string we saved in the `init` method.

### Translations

Some plugin properties like `name` in the above example can have translations. Let's extend the above example to include this functionality. First we create a translation object:

```js
const translations = {
    'en-CA': {
        helloButtonLabel: 'Hello World'
    },

    'fr-CA': {
        helloButtonLabel: 'Boujour Monde'
    }
};
```

Each property of `translations` is a language key. In this example we will have an english and french translation denoted `en-CA` and `fr-CA` respectively. Within each language object we have keys which we'll use to identify the translation string as the value. Confused? Don't be! Watch and learn:

From the example above lets remove the `get name ()` method entirely, and instead we'll add two additional lines to the `init` method:

```js
this.name = 'helloButtonLabel'; // translation object key
this.translations = translations; // give the plugin our translation object
```

That's all there is to it, your plugin will display the correct link text based on the current language of the map. Here is a full version with translations:

```js
>> HelloWorldPlugin.js

const translations = {
    'en-CA': {
        helloButtonLabel: 'Hello World'
    },

    'fr-CA': {
        helloButtonLabel: 'Boujour Monde'
    }
};

class HelloWorldPlugin extends RV.Plugins.MenuItem {
  init (alertText) {
     // replace the {0} in our string with the viewers id
     this.alertText = alertText.format(this.api.appInfo.id);
     this.name = 'helloButtonLabel';
     this.translations = translations;
  }
  // show the alert when the link is clicked
  get action () {
    return () => alert(this.alertText);
  }
}
```

What about translating the alert text? Unfortunately this is not yet possible :-1: 