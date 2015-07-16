

We propose to use elements from gitflow ( [https://www.atlassian.com/git/workflows#!workflow-gitflow](https://www.atlassian.com/git/workflows#!workflow-gitflow) ) along with a fork and pull strategy to manage our repos.  Gitflow is a branching strategy and does not recommend how to handle the various repositories, and that is the area which fork and pull will cover.

## RAMP's Gitflow Setup

The following is taken directly from RAMP's developer docs.  Some changes when working with a fork and pull strategy will be outlined at the end.

We will have two major branches: **master** and **develop** ; and three sets of support branches: **feature/*** , **release/*** , and **hotfix/***. Here's a diagram:

![](https://www.atlassian.com/git/images/tutorials/collaborating/comparing-workflows/gitflow-workflow/05.svg)

### Master Branch

Preserves the official release history. No work should be done directly on the **master** branch.

### Develop Branch

Serves as an integration branch for features. Initially forks directly from **master** branch.

### Feature Branches

Each new feature should have its own **feature/*** branch that forks off **develop**. When complete, merges back into **develop** ; should not interact with **master**.

> fork from: **develop**

> merge into: **develop**

> naming convention: **feature/***

### Release Branches

Forks off **develop** when starting a release; no new feature should be added to the **release/*** branch, only bugfixes and docs. When ready to ship, **release/*** branch is merged into **master** and tagged, and is merged back into **develop**.

> fork from: **develop**

> merge into: **master, develop**

> naming convention: **release/***

### Hotfix Branches

**hotfix/*** branches are used to patch releases. It forks off **master** and merges back into **master** (should be tagged with updated version number) and **develop**.

> fork from: **master**

> merge into: **master, develop**

> naming convention: **hotfix/***

## Fork and Pull

In a fork and pull repository setup each developer should fork the main repo and maintain a personal repository.  All development work should be done in this local repository and when it is ready to be integrated it should be submitted as a pull request to be integrated into the main repository.  Merging pull requests would be done by the project maintainer.

The will be two project maintainers, one from each team, with the position rotating accros the core devs on the regular intervals. A project maintainer cannot approve his own pull request.

## FGP Specific Changes

There are some additional changes proposed to adapt git flow for use with the fork and pull strategy.

### Feature Branches

The core repo would not contain any **feature/*** branches, feature integration should be done in developer specific repos and pull requests should be made into the core repo's **develop** or **release** branches.

### Hotfix Branches

**Hotfix/*** branches should be started in developer specific repos.  Locally fork from **master** then submit a pull request to a **hotfix** branch.  Based on how well PRs can be tested within Travis we may want to revisit having **hotfix/*** branches in core and restrict them only to developer repos like **feature/*** branches.

### CI Integration

With the fork and pull strategy it would make sense to have all pull requests along with all commits to the core repo built and tested on the continuous integration server (Travis already allows for this setup).  The **develop** , **hotfix/*** and **release/*** branches should be used for building test releases, and the **master** branch should only consist of stable releases.

