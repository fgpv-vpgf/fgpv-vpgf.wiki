# Configuration Schema

TODO: copy top level sections notes from word doc.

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

`['A', 'B', 'D']` would be valid entry and *layer A* would have a separate legend entry and controls from *layer B*.