# Refactoring Opportunities

This is an unsorted list of areas of the viewer that need attention.  Please add to this list as you come across any code you don't like working with.

- bookmark module (James will be creating a discussion item with the details - tl;dr multiple versions can create redundancy)
- LegendEntry and legend service: update to ES6 classes, clean up inheritance chains, address structured legend, remove duplicate code in legend service generators
- base UI: panels get tricky in mobile mode (can a panel be in multiple places on the stack at the same time?)
- LayerRecord: this belongs in geoApi (separation of concerns and testability)
- epsgLookup should become a plugin
- internal viewer language switch should become a plugin
- geoService exports are confusing to read, writing out explicit proxy calls might add a lot of readability for a bit more work
- identify: layer type specific code and presentation of results code can be separated, layer type code can go into LayerRecord directly or as a mixin
- layer config: layer specific config is hard to find and the schema is hard to read, moving it to classes would allow for strict typing and easy referencing and it could be used as the basis for schema generation
- layer registry: too many unrelated functions, needs sorting and allocating it to the right places