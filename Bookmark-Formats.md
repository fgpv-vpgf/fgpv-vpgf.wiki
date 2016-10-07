# Version A

`A,<Basemap>,<X-Coord>,<Y-Coord>,<Scale>,<Layer Info>`

`<Basemap>` is the id of the active basemap.

`<X-Coord>` and `<Y-Coord>` are the co-ordinates of the center of the map on the screen.  Units are defined by the projection of the `<Basemap>`.

`<Scale>` is the scale the map is currently at.

`<Layer Info>` is a list of zero or more `<Layer Item>` separated by commas (if zero, there is no comma following `<Scale>`)

`<Layer Item>` = `<Layer Code><Layer Id><Layer Settings>`

`<Layer Code>` is a two digit code specifying the layer type.  Values are

* `00` - Feature Layer
* `01` - WMS Layer
* `02` - Tile Layer
* `03` - Dynamic Layer
* `04` - Image Layer

`<Layer Id>` is the id of the layer.  It can be of variable length.

`<Layer Settings>` define properties of the layer. The layout differs depending on the `<Layer Code>`

* Feature - `<Opacity><Visibility><Bounding Box><Snapshot><Query>`
* WMS - `<Opacity><Visibility><Bounding Box><Query>`
* Tile - `<Opacity><Visibility><Bounding Box>`
* Dynamic - `<Opacity><Visibility><Bounding Box><Query>`
* Image - `<Opacity><Visibility><Bounding Box>`

`<Opacity>` is a three digit integer specifying the opacity. Values between `000` and `100` are valid.

`<Visibility>` is a binary flag indicating visibility. `1` for visible, `0` for invisible.

`<Bounding Box>` is a binary flag indicating visibility of the bounding box. `1` for visible, `0` for invisible.

`<Snapshot>` is a binary flag indicating snapshot mode in Feature Layers. `1` for snapshot mode, `0` for on-demand mode.

`<Query>` is a binary flag indicating layer queryability. `1` for queryable, `0` for not.

# Version B

`B,<Basemap>,<X-Coord>,<Y-Coord>,<Scale>,<Layer Info>`

`<Basemap>` = `<Basemap Id><Blank Basemap Flag>`

`<Basemap Id>` is the id of the active basemap.

`<Blank Basemap Flag>` is a binary flag indicating the basemap is in blank mode. Blank mode means there is a basemap, but it is set to be invisible. `1` for blank mode, `0` for normal mode.

`<X-Coord>` and `<Y-Coord>` are the co-ordinates of the center of the map on the screen.  Units are defined by the projection of the `<Basemap Id>`.

`<Scale>` is the scale the map is currently at.

`<Layer Info>` is a list of zero or more `<Layer Item>` separated by commas (if zero, there is no comma following `<Scale>`)

`<Layer Item>` = `<Layer Code><Layer Id><Children Info><Layer Settings>`

`<Layer Code>` is a two digit code specifying the layer type.  Values are

* `00` - Feature Layer
* `01` - WMS Layer
* `02` - Tile Layer
* `03` - Dynamic Layer
* `04` - Image Layer

`<Layer Id>` is the id of the layer.  It can be of variable length.

`<Children Info>` is only defined for Dynamic Layers. It is a list of zero or more `<Child Info>`, separated by semicolons (`;`). Note if one or more are present, there will be leading `;` to allow us to know when the `<Layer Id>` ends.  E.g. `<Layer Id>;<Child Info>;<Child Info>`.

`<Child Info>` represents a sublayer that is at the top of layer.  It does not have a parent sublayer; its parent is the Dynamic Layer itself. It is a list of `<Sub Child Info>`, separated by backticks (`` ` ``). The first item represents the root sublayer (the topmost in the legend structure). Any following `<Sub Child Info>` entries are considered children of the first item.

`<Sub Child Info>` describes a sublayer of a Dynamic Layer. It has format `<Opacity><Visibility><Query><Sub Layer Index>`

`<Sub Layer Index>` is a variable length integer describing the index that a sub layer is defined by in a Dynamic Layer

`<Layer Settings>` define properties of the layer. The layout differs depending on the `<Layer Code>`

* Feature - `<Opacity><Visibility><Bounding Box><Snapshot><Query>`
* WMS - `<Opacity><Visibility><Bounding Box><Query>`
* Tile - `<Opacity><Visibility><Bounding Box>`
* Dynamic - `<Opacity><Visibility><Bounding Box><Query>`
* Image - `<Opacity><Visibility><Bounding Box>`

`<Opacity>` is a two digit integer specifying the opacity. Values between `00` and `99` are valid.  The value `99` will be mapped to `100` when parsed by the application.

`<Visibility>` is a binary flag indicating visibility. `1` for visible, `0` for invisible.

`<Bounding Box>` is a binary flag indicating visibility of the bounding box. `1` for visible, `0` for invisible.

`<Snapshot>` is a binary flag indicating snapshot mode in Feature Layers. `1` for snapshot mode, `0` for on-demand mode.

`<Query>` is a binary flag indicating layer queryability. `1` for queryable, `0` for not.