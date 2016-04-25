**TODO** this needs to be verified by someone smarterer than James Rae

**TODO** this needs to be updated to reflect changes in [Pull Request 530](https://github.com/fgpv-vpgf/fgpv-vpgf/pull/530)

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

# config.service

* Parses [[Custom Attributes]] from application HTML tag and applies values to the app.  Includes any RCS calls for additional configuration
	
# injector

* injects scripts into the host webpage
    * style sheets
    * fonts
    * `core.js`  <-- this is concatenated dump of all our source javascript, created by the build process.  does not exist in src folder