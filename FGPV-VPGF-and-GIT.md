## 1. Introduction
This document presents some notes about how to work with GIT and FGPV-VPGF.
### 1.1.	Branching strategy
First, read this page [https://github.com/fgpv-vpgf/fgpv-vpgf/wiki/Branching-Strategy](https://github.com/fgpv-vpgf/fgpv-vpgf/wiki/Branching-Strategy), particularly, the « Fork and Pull » paragraph.

In summary, FGPV-VPGF project has 2 branches:
* Main branch
* Develop branch

Each developer has its own fork with 2 branches too:
* Main branch
* Develop branch

##2. Account
You must have an account to work on FGPV-VPGF project.

_(To complete)_

##3.Installation
###3.1.	GIT
[https://git-scm.com/downloads](https://git-scm.com/downloads)

###3.2.	Node.js
[https://nodejs.org](https://nodejs.org)

###3.3.	FGPV-VPGF
* From GITHUB project [https://github.com/fgpv-vpgf/fgpv-vpgf/tree/develop](https://github.com/fgpv-vpgf/fgpv-vpgf/tree/develop), click the button ‘Clone in desktop’
* Go to the specified folder
* Execute these commands:
```
npm install -g gulp-cli
npm install -g bower
bower install
npm install
```
This can take time!  Be patient.
##4.GIT environment
###4.1.	GITHUB
`https://github.com/fgpv-vpgf/fgpv-vpgf`

But mainly, your own fork of FGPV-VPGF project (see section 5 below):

`https://github.com/<yourGitAccount>/fgpv-vpgf`

There is also GITHUB desktop software.
###4.2. GIT command line
You already have installed it at step 3.1.

At the FGPV-VPGF team, the work is mainly done with the GIT command line.
###4.3.	Useful tools
* ConEmu (a nicer console with proper copy/paste, tabs) http://conemu.github.io/
* Atom, VSCode
* Greenshot (screenshot tool with auto upload option)

##5. Your own fork
###5.1.	Creating your own fork
From [https://github.com/fgpv-vpgf/fgpv-vpgf](https://github.com/fgpv-vpgf/fgpv-vpgf), click the ‘Fork’ button.

A new project is created: 
`https://github.com/<yourGitAccount>/fgpv-vpgf`.
###5.2.	Some GIT vocabulary
* Upstream `https://github.com/fgpv-vpgf/fgpv-vpgf`
* Local `c:\fgpv-vpfg`  (or where you downloaded the project)
* Origin `https://github.com/<yourGitAccount>/fgpv-vpgf`

###5.3.	Complete your GIT environment
```
git config --global user.name ""
git config --global user.email youremail@example.com

git config --global alias.co checkout
git config --global alias.ci commit
git config --global alias.cl clone
git config --global alias.br branch
git config --global alias.ba "branch -a"
git config --global alias.st status
git config --global alias.mt mergetool
git config --global alias.hist "log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short"
git config --global alias.mff "merge --ff-only"
git config --global alias.pff "pull --ff-only"
git config --global alias.rb rebase
git config --global alias.rbc "rebase --continue"
git config --global alias.lo "log --oneline"
git config --global alias.fall "fetch --all"
git config --global alias.dsf "!git diff --color $@ | diff-so-fancy"
```
```
git cl https://github.com/<yourGitAccount>/fgpv-vpgf.git fgpv
cd fgpv
git remote add upstream https://github.com/fgpv-vpgf/fgpv-vpgf
git co develop
git br –vv
```
**Notes:**

git co develop: This should automatically link to origin/develop

git br –vv: This should show all local branches and which upstreams, if any, they are connected to

###5.4.	Checkin your work
*Note: your git environment should be checked by Aly*

UPSTREAM -> LOCAL: (to refresh your local copy)
```
git fetch upstream
git checkout
git rebase upstream/develop
```
LOCAL -> ORIGIN (to update your fork and eventually make a pull request)
```
git push origin
```
Reread section 1.1 to understand how your work will eventually go into the main project.
##6.To run your local project
From your local project folder:
```
gulp serve
```
See the page:

[http://localhost:6001/build/index-one.html](http://localhost:6001/build/index-one.html)
