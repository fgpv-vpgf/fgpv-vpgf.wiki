**TODO** Migrate this to a more "architecture" style page once decisions have been finalized.

# Passing the Browser Url into the Angular Map Application

Precondition: the proposed registry of application instances needs to be present in the `global-registry`. This will be completed in the implementation of the language switch.

Each application will have a property to indicate if it should consume the URL. Ideally, can set in the app div.  E.g. `<div class="fgpv" rv-use-url="true" />`. See [custom attributes](https://github.com/fgpv-vpgf/fgpv-vpgf/wiki/Custom-Attributes) page for more background on this approach.

Each application will have an exposed property (or setter function) to receive a URL from the `global-registry`.  Similar approach to how the `currentlang` can be set from outside the app.

Code flow: In the `global-registry`, iterate through the application registry.  For each app, if it has the property indicating to use url set to true, pass `window.location` to the exposed property or setter.

Concerns: Unsure of the timing.  Is the applications already initialized prior to `global-registry` doing its thing?  Basically we need to ensure the app doesn't start processing the config file before the URL is set.  May require some extra code to make the config-loading code wait until the initializer has had a chance to pass in a URL.

# Encoding State Into a Bookmark

## What to Encode

File `statemanager.service.js` contains the relevant information we want for a bookmark.  In particular, the `state` property contains modified config object, and the `display` property contains information about the look of the site.  We can take various approaches to pick subsets of these properties to encode.

1. Lazy James takes everything.  No thinking, just grab it all.  Will likely result in a very large encoded value (2,000 to 3,000 char estimate), which could scare a user when they paste it in an email, and would hit size issues in legacy browsers (and possibly other things).
2. Smart select.  Use code to figure out what state properties have changed from the initial state (load + defaults applied), and only package those values (and their containing structures).  Would result in a best case encode size.  Cons include having to write this code, and also having to store a copy of the initial state to compare to later.
3. Custom picker. Decide on key properties to include, and let all other values revert to defaults. A balance between acceptable size and easier implementation. Will lose the ability to transfer certain settings via bookmark.
4. Other suggestions welcome.

The `_detailsData.layers[]` property should not be encoded.  This contains the ESRI Layer objects, which must be re-constructed in the application.

**NOTE**: file based user added layers will not be included in the data, as the browser security model prevents any type of local file auto-loading.

## How to Encode

Basic approach: Serialize data as string, zip the string, convert to base64

Open to other approaches.

## Size Considerations

Uncertain of the URL size limit in IE11. This [frequently cited source](https://support.microsoft.com/en-us/kb/208427) in IE11 discussions says 2083, but was published prior to IE11.  This [more recent article](https://blogs.msdn.microsoft.com/ieinternals/2014/08/13/url-length-limits/) hints that the limit is only imposed on certain "code paths" but in general IE11 can handle larger URLs.


# Restoring a Site from a Bookmark

In the lazy "Encode Everything" solution, we simply restore the bookmark'd state instead of doing the regular configuration loading.

In other solutions, the load flow will be something like the following.

* Begin configuration loading [as usual]
* Apply defaults to configuration object [as usual]
* Save default configuration [only if doing smart select solution]
* Restore the encoded bookmark object
* Merge encoded `state` values into the configuration object
    * Arrays may be tricky, as the code needs to know when to update an existing item, and when to append a new item (e.g. default layer v.s. user added server layer)
* Continue with usual startup code (create map, generate layer objects from config)
* At appropriate time, restore the encoded `display` object by merging it into the active `display` object.
* If required, apply some type of map extent repositioning.

