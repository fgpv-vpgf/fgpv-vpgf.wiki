This document outlines the future plans for our external API. It is a work in progress, nothing in this document is considered final.

### No More Plugins

Plugins as we know them now will cease to exist. Plugins can certainly simplify the process of customizing certain aspects of the viewer while at the same time limiting how users modify their viewer. Without plugins we are only left with building a full featured API - and we leave the user to make the necessary modifications to the HTML and CSS as they see fit. 

The idea of a plugin can then be interpreted as simply some user structured piece of code that uses our API and/or modifies the viewers HTML/CSS. Likely some features of the viewer will be moved out of our code base and made into a plugin as a way of speeding up the map and decreasing build sizes for those that don't need those features.

### Event Based => No Promises

There will be well defined events a user can act upon. When the viewer is loaded, or a layer is added are a few examples of event triggers.

```js
RV.map.on('center_changed', (lat, lng) => window.alert('You changed the map center!'));
```

### Class Based

Different areas of the viewer will be in different classes that the user must instantiate. The `map` class would handle tasks such as panning, zooming, identifies, etc whereas a `layer` class would be for managing a specific layer - settings, map icon, legend etc. For example:

```js
const myMap = new RV.map();
const newLayer = new RV.layer();
newLayer
    .setIcon('myImage.png')
    .setOpacity('25')
    .visibilityGroup('myGroup')
    .on('loaded', () => newLayer.element.prependTo("#my visibility group")) // I don't want it at the bottom of the visibility group (default)
    .map(myMap);

// or I don't want to show it at all, instead show a cat picture
newLayer.on('loaded', () => ("#my visibility group").append('<img src="cat.png" />'))
```

### Anchor points

To make it easier for users to find important DOM positions, they can use defined selectors as a starting point. So, for example, adding a map navigation button might go something like this:

```js
$.RV('map_nav').append('<my html here>');
```



