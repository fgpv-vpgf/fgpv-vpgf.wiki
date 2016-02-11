The following attributes are defined on the application's DOM node (e.g. `<div class="fgpv" th-config="myConfig.json"></div>`).

**langs** an array of strings containing two letter language codes which are available for configuration

**config** either a global variable or a string with parameter replacement for languages

* **config variable** should be structured with one key per language, and an object under each key representing the full configuration
* **config resource** a relative URL to a configuration file, it should contain the token `$LANG` which will be replaced by the currently configured language code

**service-endpoint** a URL pointing to an RCS instance

**keys** an array of string representing keys to be retrieved from the RCS

These will be prefixed with the project's initials once we figure out a name for the project.