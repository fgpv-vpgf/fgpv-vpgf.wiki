_to be vetted by the group_

The Geo tier is part of an individual angular map application.  It manages the state of things related to the map, and contains map related functions that are app specific (i.e. stuff that should not be in geoApi).

# State-things 

## Layer Registry

This is an object contains pointers to the layer information objects (see below) for layers that are in the map.  The pointers are indexed by layerId.  This should be treated as the official source for layer data.  Note that this is one of the instances where we permit things specific to a mapping API (the layers) to exist outside of the geoApi library.

## Layer Information Objects

These objects house core information about a layer.  For now, they consist of the [API layer object](https://developers.arcgis.com/javascript/jsapi/layer-amd.html), and if applicable, the [attribute data bundle](https://github.com/fgpv-vpgf/geoApi/wiki/Attribute-Loader-Architecture#attribute-data-structure) for that layer.  It also contains the config object specific for the layer (called state, as it can change from the original config values).  The structure can be expanded to house more information as required.  Alternate field names may be proposed.

```
{
    layer: {ESRI API Layer Object},
    attribs: {Attribute Data Object},
    state: {Layer Config Object}
}
```

If the `attribs` property is not present, that indicates that the attribute situation has not yet been resolved; attributes are still downloading, or the system is still processing to determine if the layer has attributes.  If the property is an empty object, it indicates the layer has no attribute values available.

## Layer Order 

This is an array of layerId strings. The order of the array matches the order of layers as they appear in the map stack.  Index 0 is the first layer above the basemap.  This should be treated as the official source for layer order.  Note that ESRI API 4 will permit mixing of image and vector layers.  We will not be adopting this for the initial release of fgpv viewer.  However, by using one array instead of two arrays, we will be better positioned to change.

## Legend Structure

This is a structure that captures how the legend will appear in the app.  It contains things like order, nesting levels, layerIds, and state values for properties like visibility and transparency.  

When using a custom legend (i.e. something specific supplied by the config), this structure will be built once and then remains static except for changes to state variables.  Layer re-ordering is not supported for custom legends.  When using a default legend (i.e. nothing is supplied, the application generates a legend from service information), the structure is generated at load time and re-generated every time a layer re-order occurs.  Regeneration is easier than writing code to synchronize the ojbect with a re-order event.


Sample structure (to be vetted!!  also should be compared to what is in the config spec -- they should align as closely as possible)
```
[
    {
		type: "leaf",
	    layerId: "lyr1",
		visible: true,
		alpha: 0.8
	},
	{
		type: "group",
		group: [
			{
				type: "leaf",
				layerId: "lyr3",
				visible: true,
				alpha: 1
			},
			{
				type: "leaf",
				layerId: "lyrMystery",
				visible: false,
				alpha: 0.5
			}			
		]
	}
]
```

# Functiony-things

A function to generate the legend structure object.  Input would likely be a config object, and the Layer Order state object.
