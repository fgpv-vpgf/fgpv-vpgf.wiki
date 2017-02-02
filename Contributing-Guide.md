So you've written some code, tested it, and pushed it to your forked repo. Now what? Maybe you haven't even gotten this far. Fear not, this guide will get you on the right path to sharing your work with this project. Before you continue with this guide, you should have a basic understanding of two important concepts we follow:

### Git Rebase
  > Reapply commits on top of another base tip

  ![](http://i.imgur.com/kyMy3qU.gif])
  - See: [Git Branching - Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
  - See: [Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)

### The fork and pull model

  > The Fork & Pull Model lets anyone fork an existing repository and push changes to their personal fork without requiring access be granted to the source repository. The changes must then be pulled into the source repository by the project maintainer. This model reduces the amount of friction for new contributors and is popular with open source projects because it allows people to work independently without upfront coordination. [...] Pull requests are especially useful in the Fork & Pull Model because they provide a way to notify project maintainers about changes in your fork.


## Use Git Rebase

For private forks (i.e. personal repos) use `git rebase` to keep the commit graph as linear as possible.  See this [rebase blogpost](http://randyfay.com/content/rebase-workflow-git) for more details.

Essential workflow:
```shell
# get latest from upstream
git checkout develop
git pull --ff-only upstream/develop
# if you didn't mess up your local develop this should always work
# if you did this will warn you and you can take your work into a separate branch

# start working on your code
git checkout -b myNewFeature
# do some work
git add ...
git ci

# find out more people checked into upstream/develop
git fetch upstream
git rebase upstream/develop
# if all goes well this will reapply your commits and merge changes
# if not it will stop periodically to ask you to merge changes
git push origin myNewFeature
# if myNewFeature already exists on origin you may need to use -f
# this is fine, you will not break anything on upstream as long
# as you only use -f when pushing to origin
```

If you've made a few mistakes and need to edit some commits use `git rebase -i` (interactive mode).  This will present you with a list like this:
![git rebase prompt](https://i.imgur.com/pYrMWuJ.png)
at which point you can follow the instructions provided and edit, remove or reorder commits as necessary.



## Contributing:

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


