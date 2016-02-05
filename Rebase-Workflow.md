# Using `git rebase`

For private forks (i.e. personal repos) try to use `git rebase` to keep the commit graph as linear as possible.  See this [rebase blogpost](http://randyfay.com/content/rebase-workflow-git) for more details.

Essential workflow:
```sh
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