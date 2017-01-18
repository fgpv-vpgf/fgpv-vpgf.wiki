# Plugins and External API

The viewer exposes and external API for host pages to consume as well as the ability to load plugins for building components which can blend into the viewer itself.

## Plugin Hierarchy

For the moment we can keep the hierarchy fairly flat.  As first steps we want plugins for:
- Menu (inserted into the side navigation menu and have an on click action)
- MapNav (added as icons in the bottom right of the map and also trigger on click)
- Map (no UI component, but can bind to internal map events like `hover` or `identify` and override certain behaviours)

Other plugins to look at:
- AppBar (either the main area or in the mode specific bar)
- Customized Map Plugins (we may want a Tooltip or a WmsParse plugin which do not require knowledge of all the map events and simplify the interface for plugin authors who are not familiar with the viewer internals)

## Core Plugins

We will designate some plugins as `core`.  These will be plugins which are rolled into the viewer code (i.e. not separate loading required) and will probably have simpler initialization from within the viewer (this is TBD, but may be a single entry in the config or as an extra attribute on the DOM node).  This should avoid the issue of having to load too many plugins to accomplish relatively simple and common tasks.

## Plugins to Design

[Clip-Zip-Ship plugin](https://github.com/fgpv-vpgf/fgpv-vpgf/wiki/Clip-Zip-Ship-Plugin)

Geolocation (moving existing functionality into a plugin)

Language Switch (moving existing functionality into a plugin)

Bookmark (moving existing functionality into a plugin)

WMS Custom Parsing

External Datagrid

Widgets

## API Calls

- getDiv (needs renaming)
  - Proposed `getDiv( templateString, data, options )`
    
    `templateString` would be an Angular template (plain HTML would still be parsed correctly)
    
    `data` would be passed through the scope to be available to the template
    
    `options` may start unused but eventually grow to allow things like size, location, buttons, etc to be specified
  - Scope would make `api` and `self` available

    `api` would be the external API passed from the application for convenience

    `self` is the `data` argument
  - ex:
    ```
    <template>
      <randomHtml />
      { self.name }
      { api.mapId }
    </template>
    ```
- getDialog
- filters
- add/remove layer
- place symbol at XY
- layer settings
- export map (bypassing existing dialog)
- pan map
- basemap switch
- get/set area of interest
- getLegendSymbology
- getLayer
- list visible layers