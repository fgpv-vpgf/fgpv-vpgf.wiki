**TODO** Migrate this to a more "architecture" style page once decisions have been finalized.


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

# Bookmark Interface

The angular map app will expose two functions.  `getMapState()` will return the above encoded information to the caller.  `restoreMapState(encoding)` takes an encoded information package (as string) and applies it to the angular application.

# Passing the Browser Url into the Angular Map Application

Revelation - we don't. Parameters required by the angular map application will be passed in via exposed properties or functions. It is the hosting page's responsibility to do URL parsing and put the appropriate bits of information into the right locations on the app.

Corollary - The hosting page is also responsible for any mechanism for providing the user a bookmark link.

# Restoring a Site from a Bookmark

In the lazy "Encode Everything" solution, we simply restore the bookmark'd state instead of doing the regular configuration loading.

In other solutions, the load flow will be something like the following.

* Host page provides encoded bookmark to application
* Application begins configuration loading [as usual]
* Apply defaults to configuration object [as usual]
* Save default configuration [only if doing smart select solution]
* Merge bookmarked `state` values into the configuration object
    * Arrays may be tricky, as the code needs to know when to update an existing item, and when to append a new item (e.g. default layer v.s. user added server layer)
* Continue with usual startup code (create map, generate layer objects from config)
* At appropriate time, restore the bookmarked `display` object by merging it into the active `display` object.
* If required, apply some type of map extent repositioning.

An alternative suggestion, which is simpler but would cause the map layers to potentially load twice, is to treat the bookmark as a re-load, similar to a language switch.  The site loads, we then make a new bookmarked config, and trigger the config-switch (this process already exists).
