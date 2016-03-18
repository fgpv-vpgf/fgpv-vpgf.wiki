# Configuration Schema

TODO: copy top level sections notes from word doc.

## Parsing Notes

The configuration object may be composed from multiple sources, and all of these fragments can be combined to form a single configuration object.  Fragments do not have to validate against the config schema individually, but the final schema must validate.  It may be possible that not all config fragments are necessary for the initial loading of the map and the parser could take advantage of this to somehow identify the config fragments necessary for initial loading.  The parsing would be split between an initial config (i.e. a full, validating config object) and supplementary config fragments (objects which validate when merged with a config object).  This function is not critical for the initial release of the viewer but may result in a better user experience.

## Legend

The viewer will have three options for legend types: `auto`, `symbols` or `structured` (`symbols` may remain unimplemented for some time as `auto` and `structured` have been the two types discussed and agreed upon by the wider team).

**auto**: the structure will follow the structure of the `layers` section of the schema, symbology will be scraped from services where possible
**structured**: the structure will be provided by the legend object, symbology will be provided explicitly for each node
**symbols**: the structure will follow the the structure of the `layers` section of the schema, but symbology will be populated from the legend object (essentially flattening the structure of the `legend` object)

### Grouped Layers

ESRI Dynamic layers and WMS layers provide options for one endpoint to support multiple layers.  Unfortunately due to the differences in the way groups are managed it is not possible to deal with them in a uniform manner.

#### WMS Layers

WMS Layers will have additional options to provide a listing of layer names (i.e. the `<name>` elements in the capabilities document) to enable the various layers.  This listing will be an array and treated as a flat list.

Example WMS:
- layer A
  - layer B
- layer C
  - layer D

`['A', 'B', 'D']` would be valid entry and *layer A* would have a separate legend entry and controls from *layer B* in `auto` mode.

#### Dynamic Layers

Dynamic layers do not allow for layer groups to contain any layer information of their own and so it does not make sense to track layer groups in isolation.  Having a sublayer selected in a dynamic layer has a different meaning than in WMS layers.

Example Dynamic Map Service:
- layer 0
  - 1
    - 2
    - 3
    - 4
  - 5
- 6

Entries can selected from different levels (ex: `[1, 6]`) and will imply the inclusion of all sublayers (in the example 2, 3, 4 would be included by 1.  Each layer included will also have the additional properties of `visibility` and `attributes`.  If `attributes` is not set then attributes will not be fetched for the layer nor will the datatable be active for the sublayer.  Queryable will not be set per layer: all queries will be governed by visibility.

We assume the inclusion is properly formatted (ex: `[1, 2]` will result in sublayer 2 being included twice - once under root and once more time under 1).

### Structured Legends

Proposed structure for structured legends:
```js
{
  name: "string",
  children: [
    { icon: "red data url", label: "red part of the map" },
    {
      name: "wms",
      children: [
        { icon: "something other than legend graphic for layer A", label: "random text" },
        { icon: "something else which is still not legend graphic for layer A", label: "holderIpsum.sentence()" },
      ],
      layerId: "wms-042",
      index: "A"
    },
    {
      name: "some feature layer",
      children: [
        { icon: "starfield.gif", label: "holderIspum.sentence(maxInt)" }
      ],
      layerId: "layer9000"
    },
    { icon: "green data url", label: "green part of the map" }

  ]
}
```