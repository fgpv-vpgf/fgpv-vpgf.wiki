# fgpv-vpgf

[![Join the chat at https://gitter.im/fgpv-vpgf/fgpv-vpgf](https://img.shields.io/badge/GITTER-join%20chat-green.svg?style=flat-square)](https://gitter.im/fgpv-vpgf/fgpv-vpgf?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

[![Issue Stats](http://www.issuestats.com/github/fgpv-vpgf/fgpv-vpgf/badge/issue?style=flat-square)](http://www.issuestats.com/github/fgpv-vpgf/fgpv-vpgf)<br />
[![PR Stats](http://www.issuestats.com/github/fgpv-vpgf/fgpv-vpgf/badge/pr?style=flat-square)](http://www.issuestats.com/github/fgpv-vpgf/fgpv-vpgf)

[![Code Climate](https://codeclimate.com/github/fgpv-vpgf/fgpv-vpgf/badges/gpa.svg)](https://codeclimate.com/github/fgpv-vpgf/fgpv-vpgf)<br />
[![Issue Count](https://codeclimate.com/github/fgpv-vpgf/fgpv-vpgf/badges/issue_count.svg)](https://codeclimate.com/github/fgpv-vpgf/fgpv-vpgf)

[![Dependency Status](https://david-dm.org/fgpv-vpgf/fgpv-vpgf.svg?style=flat-square)](https://david-dm.org/fgpv-vpgf/fgpv-vpgf)<br />
[![devDependency Status](https://david-dm.org/fgpv-vpgf/fgpv-vpgf/dev-status.svg?style=flat-square)](https://david-dm.org/fgpv-vpgf/fgpv-vpgf#info=devDependencies)

Federal Geospatial Platform Visualiser / Visualisateur pour la Plateforme géospatiale fédérale

## Getting Started

### Requirements:

- [NodeJS](https://nodejs.org/)
- [Bower](http://bower.io/) `npm install -g bower`
- [Gulp](http://gulpjs.com/) `npm install -g gulp`

### Running a local build:

0. Clone repo
0. Switch to `develop` branch for latest features (not guaranteed to be stable); `master` for stable, released code.
0. Run `npm install` to install dependencies
0. Run `gulp serve` to build and launch a dev server

### Contributing:

0. Fork repo & create your own branch
0. Make changes on your own fork & branch (add features/fix bugs/etc.); When adding a new feature, please add unit tests if you can.
0. **Run `gulp test` and make sure your changes pass all tests.**
0. Add and commit your code. We have a special format for commit messages to follow for the purpose of patch logs. See [contributing guidelines](https://github.com/fgpv-vpgf/fgpv-vpgf/blob/develop/CONTRIBUTING.md) for more detailed descriptions.
0. `git fetch upstream` to fetch latest updates from the develop branch in main repo.
0. `git rebase upstream/develop` to rebase your changes on top of the latest develop changes
0. `git push -u origin <YOUR BRANCH NAME>`
0. Open new pull request from main repo and make sure base branch is `fgpv-vpgf/develop` and *NOT* master.

We use a fork and pull model for contributions, see our [contributing guidelines](https://github.com/fgpv-vpgf/fgpv-vpgf/blob/develop/CONTRIBUTING.md) for more detailed descriptions.

## Rebase Workflow

We use `git rebase` to integrate new changes into our code. It modifies the commit history into one clean timeline.

If you were working from an old version of the develop branch, your commit history has essentially diverged from develop. When you rebase, you are updating your develop branch to the latest version, and then putting your commits on top of that. 
We usually rebase on top of our develop branch using `git rebase upstream/develop`

Here's a visualization of the process:


![](http://i.imgur.com/kyMy3qU.gif])


For a more detailed article on rebase workflow, check out [this tutorial](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/conceptual-overview).

## Gulp Tasks

### Most Important Commands

- `gulp clean`

    Remove all files from the build and temp folders.

- `gulp test`

    Runs all unit tests using karma runner, jasmine, and sinon with phantomjs. Depends on vet task, for code analysis. Can specify additional browser to run tests in karma.config.js.

- `gulp serve:dev`

    Serves the development code. The goal of building for development is to do it as fast as possible, to keep development moving efficiently. This task vet JS code and serves all code from the source folders and compiles SASS to CSS in a temp folder. Reload on file change.

- `gulp dist`

    Generate tgz and zip files for distribution [zip, tgz]


###Other Commands
#### Code Analysis

- `gulp vet`

    Performs static code analysis on all javascript files. Runs jshint and jscs.

- `gulp vet --verbose`

    Displays all files affected and extended information about the code analysis.

- `gulp plato`

    Performs code analysis using plato on all javascript files. Plato generates a report in the reports folder.

#### Testing

- `gulp test --coverage`

    Additionally generates a test coverage report.

- `gulp test:auto`

    Runs a watch to run all unit tests.

#### Cleaning Up

- `gulp clean-sass`

    Remove all styles from the temp folder.

#### Styles

- `gulp sass`

    Compile sass files to CSS, add vendor prefixes, and copy to the temp folder.

#### Serving Development Code

- `gulp serve:dev --test`

    Runs unit tests on file change as well.
