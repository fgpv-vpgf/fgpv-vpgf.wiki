### Sample of planned releases

> Current release: **v1.2.0**

> Upcoming release: **v1.2.1**

> Future release: **v1.3.0**

### Master Branch

Only contains production releases. No work should be done directly on the master branch.

### Develop Branch

Serves as an integration branch for upcoming backwards-compatible features. Initially forks directly from master branch.

### Release Branch

> fork from: **develop**

> merge into: **develop** and **master**

> naming convention: **release-v***

Almost reflects the desired state of the new release. Except for backwards-compatible bug fixes, no new functionality or improvements should be made here.

### Merging backwards-compatible functionality

This includes all new feature and improvement requests. 

If the PR or its related issue have been assigned a release version that:
- is the next release version but no release branch exists, merge into develop
- is in the release following the current release branch version, merge into develop

In all other cases, do not merge. 

### Merging backwards-compatible bug fixes

Bug fixes are generally not assigned a release version unless the next release is a planned patch release. This can occur if there are no new features or improvements scheduled in the near future but we'd like to address a bunch of issues in the meantime. If the next release is a planned patch release, follow the same steps as **Merging backwards-compatible functionality**.

If the next planned release is a minor release:

- Merge into the release branch if one exists
- Otherwise merge into develop

Testing can begin as soon as a release branch is created. It's important to update the appropriate branch release draft when your PR is merged with the issue that was closed and any additional information outside users or testers should know about.