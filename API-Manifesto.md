This document outlines the future plans for our external API. It is a work in progress, nothing in this document is considered final.

### Startup flow

The API will be available anytime after the `rv-main.js` file is loaded. Generally your custom code would go inside an initializing function such as:

```js
RV.onReady(function() {
    heyNow();
    // more code here...
});

function heyNow() {
    window.alert('Hey now');
}
```

### No More Plugins

Plugins as we know them now will cease to exist. Plugins can certainly simplify the process of customizing certain aspects of the viewer while at the same time limiting how users modify their viewer. Without plugins we are only left with building a full featured API - and we leave the user to make the necessary modifications to the HTML and CSS as they see fit. 

Of course the API will in some cases generate the needed HTML. When adding a layer through the API, a layer will be placed in the legend. If the user wants to further modify it they can select it, append, amend, or delete it entirely and insert some other HTML snippet in its place using jQuery.

> This may not be feasible in some cases, we need to see how this interacts with angular bindings. Though I'm sure no one expects to retain angular bindings and functionality when fully replacing a default layer DOM element with your own.

The idea of a plugin can then be interpreted as simply some user structured piece of code that uses our API and/or modifies the viewers HTML/CSS. Likely some features of the viewer will be moved out of our code base and made into a plugin as a way of speeding up the map and decreasing build sizes for those that don't need those features.

### Event Based => No Promises

There will be well defined events a user can act upon. When the viewer is loaded, or a layer is added are a few examples of event triggers.

```js
RV.map.on('center_changed', (lat, lng) => window.alert('You changed the map center!'));
```

### Class Based

Different areas of the viewer will be in different classes that the user must instantiate. The `map` class would handle tasks such as panning, zooming, identifies, etc whereas a `layer` class would be for managing a specific layer - settings, map icon, legend etc. For example:

```js
const myMap = new RV.map(document.getElementById('map'), {zoom: 2});
const newLayer = new RV.layer();
newLayer
    .setIcon('myImage.png') // perhaps this is classed
    .setOpacity('25')
    .visibilityGroup('myGroup')
    .map(myMap);

// I don't want to show it at all, instead show a cat picture
RV.map.on('layer_added', ("#my visibility group").append('<img src="cat.png" />'));
```

### Anchor points

To make it easier for users to find important DOM positions, they can use defined selectors as a starting point. So, for example, adding a map navigation button might go something like this:

```js
$.RV('map_nav').append('<my html here>');
```

### API Class List

Spit-balling some classes from Google API:

- LatLng
- Marker
- MarkerClusterer
- InfoWindow 
- Shapes
- Symbols
- GroundOverlay
- Polygon
- HeatmapLayer

### Food For Thought

- Should the API overlap some/all of the config options? What criteria is used to determine this?
- We need to render some HTML for the user, like displaying an API added layer on the map. What about the legend entry? 
- Would angular bindings work when the user moves/changes some viewer generated HTML?

