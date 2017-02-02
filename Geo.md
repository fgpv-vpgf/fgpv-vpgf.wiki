The Geo module contains all map specific functionality, either implemented in this module, or exposed through GeoAPI.

# gapi.service.js

Exposes the `geoApi` interface on `geoService.gapi` once it has been loaded (external library)

# geo.service.js

Wraps all calls to GeoAPI and also tracks the state of anything map related (ex: layers, filters, extent history).

## geo-search.service.js

Implements the geosearch functionality. It consumes five external geogratis services; provinces, concise, suggest, locate, and geonames.

## identify.service.js