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

At the FGPV-VPGF team, the work is mainly done the GIT command line.
###4.3.	Useful tools
* ConEmu (a nicer console with proper copy/paste, tabs) http://conemu.github.io/
* Atom, VSCode
* Greenshot (screenshot tool with auto upload option)

