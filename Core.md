The core module is intended for **viewer specific** reusable functionality, which differs from the common module in that common is for **generic** functionality. 

# bookmark.service.js

Encodes and decodes bookmarks. Able to provide an encoded bookmark based on the current viewer state as well as consume a bookmark, restoring state to match the provided bookmark

# config.service.js

This service is responsible for loading and parsing the supplied configuration. 

# constant.service.js

As the name implies, this service should store constant values such as event names, bookmark versions, or translation names.

# core.run.js

Runs early during viewer startup, this file is mostly responsible for binding the viewers external API to the map. There are two phases here:

- preLoadApiBlock: Allows API calls to be exposed before map creation
- apiBlock: Allows API calls to be exposed after map creation

This file also initializes multi language support, and initializes RCS calls. 