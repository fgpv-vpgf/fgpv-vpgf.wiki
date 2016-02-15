During development, there can often be times where a new change to the [geoApi library](https://github.com/fgpv-vpgf/geoApi) is committed and needs to be consumed by the fgpv viewer.  The following steps should make that happen.

## Pick a New Version Number.

We are using [semantic versioning](http://semver.org/), and here is a short version of what to do if you don't care about that stuff:
- find the last tag in the repo: https://github.com/fgpv-vpgf/geoApi/tags
- if it is in the form `a.b.c` use `a.b+1.0-1` (e.g. `0.5.0` becomes `0.6.0-1`)
- if it is in the form `a.b.c-n` use `a.b.c-n+1` (e.g. `0.5.0-3` becomes `0.5.0-4`)

## Change Package Number in geoApi

In geoApi, file `package.json`, update the `version` property to the new version number.  Do not include the `v`.  Commit the file to a local branch (i.e. one you can delete later).

## Tag the build and push to the geoApi repo

Tag the repo using the following commands (using `v0.4.0-4` as example, where upstream points to the main geoApi repo)

```
git tag v0.4.0-4
git push upstream v0.4.0-4
```

## Check Build Progress on Travis

Tagging the geoApi repo will cause Travis to make a new build with that tag.  Go to the [Travis website](https://travis-ci.org/fgpv-vpgf/geoApi/builds) and ensure the build has completed before proceeding. 

## Update fgpv to Consume the New geoApi

In the fgpv viewer, file `bower.json`, update the `dependencies.geoapi` value to refer to the new version number.

## Refresh Your Local Library
Run `npm install` on the viewer repo to have the latest version of geoApi pulled from the server.  Check that the contents of `lib\geoapi` are updated.