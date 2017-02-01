The common module has a mix of functionality that is used in various other modules. You should add **generic** functionality in this module if it could be used by 2 or more other modules.

# formatters.filter.js

Custom angular filters can be added here. Currently this file includes date formatting and url detection in strings.

# graphics.service.js

Contains helper functions for working with svg and canvas objects.

# keycodes.constant.js

Often used for determining event key presses, this maps keyboard keys to their numerical values for easier readability.


***

There are three high level panel types; the main panel, the side panel, and the filters panel. Within these high level panels are child panels, such as the legend, settings, or datatables. Since multiple child panels can be open inside a high level panel, the following two files handles the animation and display of this functionality.

# statemanager.service.js



# displaymanager.service.js