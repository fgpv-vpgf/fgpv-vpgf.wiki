We decided to adopt the **Gitflow** workflow as our branching strategy. Here's an article from Atlassian explaining how it works: [https://www.atlassian.com/git/workflows#!workflow-gitflow](https://www.atlassian.com/git/workflows#!workflow-gitflow)

## tl;dr

Do not work _directly_ on **master** anymore; checkout **develop** and do work on that. For a new feature create a **feature/[feature-name]** branch forking off **develop**; merge it back into **develop** when done.

## Longer Summary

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