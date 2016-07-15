This extension will offer users the possibility to clip, zip and ship data from a predefined set of layers.  Based upon the layer selected,
the user will have to set/select a number of parameters from a web form to complete the transaction.  Once the form is submitted, a message will
inform the user if his/her request was succesfully transmitted or not.

##Plugin input:
- name of all layers [array]
- list of coordinates of the map extent/bbox/polygon [wkt, geojson, bbox, url]

##Plugin output:
- html form [`<div id="FMEServices">...</div>`]

##Plugin connection
ToDo ...

##Plugin interaction
ToDo ...

##High level implementation diagram
![clip, zip, ship implementation diagram](https://github.com/marklague/clip-zip-ship-plugin/blob/master/CZSplugin.png)