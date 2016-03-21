**TODO** this needs to be verified by someone smarterer than James Rae

# app-seed

* Walks through html document, looking for tags containing the map directive
* Instantiates each found tag
	
# global-registry

* Creates `window.RV` registry to store stuff that is available for all applications
* Adds in values to that registry (currenlty, consists of esri api url and geoApi loader promise)
* Planned additions:
    * language toggle function
    * url pass-in mechanism
    * registry of application instances
	
# global-registry.service

* maps `window.RV` to angular service `globalRegistry`, which other angular things can easily access
	
# injector

* injects scripts into the host webpage
    * style sheets
    * fonts
    * `core.js`  <-- this is concatenated dump of all our source javascript, created by the build process.  does not exist in src folder