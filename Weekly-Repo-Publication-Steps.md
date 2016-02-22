These are the steps to do the weekly tagging and push to `master` branch for the project.

## Pick a New Version Number.

We are using [semantic versioning](http://semver.org/), and here is a short version of what to do if you don't care about that stuff:
- find the last tag in the repo: https://github.com/fgpv-vpgf/geoApi/tags
- if it is in the form `a.b.c` use `a.b+1.0` (e.g. `0.5.0` becomes `0.6.0`)
- if it is in the form `a.b.c-n` use `a.b.c` (e.g. `0.5.0-3` becomes `0.5.0`)

## Change Package Number in geoApi

In geoApi, file `package.json`, update the `version` property to the new version number.  Do not include the `v`.  Commit the file to a local branch (i.e. one you can delete later).  Example commands:

```
git checkout myTempBranch
git commit -am 'chore(build): version 0.7.0'
git push origin myTempBranch
```

## Pull the Changes into geoApi/develop Branch

Submit a Pull Request for the branch that was pushed above onto `geoApi/develop` branch.  Wait for [travis](https://travis-ci.org/fgpv-vpgf/geoApi/builds) to finish testing the Pull Request. Merge the PR into `geoApi/develop`

## Tag the geoApi build and push to the master branch

The majority of this work is done by a script.  To use the script, you will need the [standard git aliases](https://github.com/fgpv-vpgf/fgpv-vpgf/wiki/FGPV-VPGF-and-GIT#53-complete-your-git-environment) defined on your machine.  The script takes a parameter to use the name of the remote that points to the upstream repo.  The first `bash` statement is only required if you are not already in a bash shell.

The script will give a verification message prior to doing any real work.  Be sure to check that the version number and upstream remote name are indeed correct prior to accepting the verification prompt.

```
bash
git checkout develop
UPSTREAM=myUpstreamRemoteName bash masterUpdate.sh
```

## Update fgpv Version Numbers

In the fgpv viewer

* file `bower.json`, update the `dependencies.geoapi` value to refer to the new version number.
* file `package.json`, update the `version` value to refer to the new version number.

Commit the files to a local branch (i.e. one you can delete later).

## Refresh Your Local Library

Run `npm install` on the viewer repo to have the latest version of geoApi pulled from the server.  Check that the contents of `lib\geoapi` are updated.

Run a `gulp test` to ensure things are still working. It would also be a good idea to run the site and ensure it loads.

## Pull the Changes into fgpv/develop Branch

Submit a Pull Request for the branch that was pushed above onto `fgpv/develop` branch.  Wait for [travis](https://travis-ci.org/fgpv-vpgf/fgvp/builds) to finish testing the Pull Request. Merge the PR into `fgpv/develop`

## Tag the fgpv build and push to the master branch

This script works the same way as the geoApi script.  Be sure to follow the same instructions and verifications.

```
bash
git checkout develop
UPSTREAM=myUpstreamRemoteName bash masterUpdate.sh
```