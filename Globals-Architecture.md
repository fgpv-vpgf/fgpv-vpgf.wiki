Globals focuses on stuff that is stored at the page level. It is outside of the stuff that resides in individual angular apps (each map on a page is an angular app). 

An object named `fpgv` (name to be adjusted when final project name is chosen) is used for storing state information outside of individual angular map apps.

* Contain a map registry. Used by the main page to know what maps are active in it, apply refreshes, etc.
* Should be able to load and store a bookmark for maps. Used for refreshes, page state preservation.
* Code to handle a page-level language switch.  Would involve pushing new language to all registered maps, and possibly orchestrating a state-save and state-restore.
* Should store a logging level variable. Would normally be something like "error only", but if we change it in debug mode to something more verbose, we can then get detailed logs in the console.


Note about page reloads & language: 
Unlike RAMP, we cannot assume an entire page reload when a language change or a basemap tile schema change happens.  When one of these events happen, the angular map apps affected will be refreshed using state data stored in fpgv global object.
Ideally on a basemap tile schema change, we should be able to update the angular apps without a full destroy/recreate.  The map & layer objects will likely need to be regenerated (as they get schema-locked when the first layer is added), but all the other UI parts should be able to update using the angular bindings. 