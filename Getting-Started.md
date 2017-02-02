This section will help you run a local version of the viewer; useful for contributing to this project! 

## Tools we use

Below is a list of the software you'll need to download and install before continuing:

- A source code editor. We use [Visual Studio Code](https://code.visualstudio.com/), but feel free to use one you're most comfortable with.
- [Git](https://git-scm.com/downloads)

  > A version control system (VCS) for tracking changes in computer files and coordinating work on those files among multiple people.

- [Node.js](https://nodejs.org/en/) 
  
  > Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. Node.js' package ecosystem, npm, is the largest ecosystem of open source libraries in the world.

## Github and Fork

Now that you've got all the required software installed, you'll want to make an account on github.com (if you haven't already done so). Once signed in, fork this project so you have your own copy. 

## Setting up the environment

Next we'll install some node.js packages, clone your forked copy of this project, and get it ready to be run locally on your machine.

1. First, open git bash, or a command terminal where git is installed
2. Change your current working directory to one where you'd like to store this project
3. Run the following commands:
  - `npm install -g bower`
  - `npm install -g gulp`
  - `git clone git@github.com:(YOUR GITHUB USERNAME)/fgpv-vpgf.git`
  - `git remote add upstream https://github.com/fgpv-vpgf/fgpv-vpgf.git`
  - `git fetch --all`
  - `git checkout develop`
  - `npm install`
 
## Running a local copy

Using the command `gulp serve`, you can now open your preferred browser and navigate to `http://localhost:6001/build/samples/index-one.html`. You should see the viewer loading on your screen.

Take a moment to browse the `http://localhost:6001/build/samples/` folder. There are a few different pages you can load and test. `index-fgp-en.html` is an embedded map with no layers by default. Also look at the `.json` config files to start understanding the various options available for customizing the map.


## Useful Commands

|Command|Description|
|---------|----------|
|`gulp serve`|Runs a local server|
|`gulp serve --guts`| Runs the local server without running jshint |
|`gulp test`| Runs unit tests and jshint |
|`gulp clean`| Removes all files from build folder |
|`gulp dist`| Generates tgz and zip files for distribution |
|`gulp sass`|Compile sass files to CSS, add vendor prefixes, and copy to the temp folder.|
|`gulp clean-sass`|Remove all styles from the temp folder.|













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