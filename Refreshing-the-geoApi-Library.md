During development, there can often be times where a new change to the [geoApi library](https://github.com/fgpv-vpgf/geoApi) is committed and needs to be consumed by the fgpv viewer.  The following steps should make that happen.

# Pick a New Version Number.

TODO fill in arcane details of version numbers, or link to something about it.

Safe guess: look at current version number and bump the digit after the dash.  E.g. `v0.4.0-3` would bump to `v0.4.0-4`

# Change Package Number in geoApi

In geoApi, file `package.json`, update the `version` property to the new version number.  Do not include the `v`.

# Push geoApi to github

Push the updated code, including the updated `package.json` to the develop branch of the geoApi repo.

# Tag the geoApi Repo

Tag the repo using the following commands (using `v0.4.0-4` as example, where upstream points to the main geoApi repo)

```
git tag v0.4.0-4
git push upstream v0.4.0-4
```

# Check Build Progress on Travis

Tagging the geoApi repo will cause Travis to make a new build with that tag.  Go to the [Travis website](http://travis.ci.org) and ensure the build has completed before proceeding. 

# Update fgpv to Consume the New geoApi

In the fgpv viewer, file `bower.json`, update the `dependencies.geoapi` value to refer to the new version number.

# Refresh Your Local Library
Run `npm install` to have the latest version of geoApi.  Check that the contents of `lib\geoapi` are updated.