## Pull Request Process

- a PR can be opened at any time
- PRs must be assigned when they are opened (try to pick someone familiar with the area of the code being changed)
- reviewers should announce on gitter before merging if the PR has been open for less than an hour (e.g. if this is a quick bugfix try to call out before merging in case anyone wants to have a look)
- reviewers must announce on gitter before merging if multiple PRs are reviewed and ready to be merged for the same project
- most PRs should be subjected to the same 2 reviewers rule (exceptions are milestone builds and very small changesets - less than 10 lines or so), the assigned reviewer must find a second reviewer if necessary
- if the PR comments are not trivial the reviewer should reassign the PR to the dev who opened it and the dev should add an estimate for the work required to address the comments

Violators will be fined in muffins.

## Tiered Review Process
*Older process*

We may start this again if PR volumes increase and we need some more formal process around it.

1. PR’s will be initially performed by the designated “merger” for the week (as per https://github.com/fgpv-vpgf/fgpv-vpgf/wiki/PR-Rotation, or next person on the list if it is their own PR).  
   * This individual will be the first line of defense for programmatic/stylistic reviews.  
   * They will also be responsible for tagging a relevant individual from two functional areas (UI & Backend) to act as a secondary “specialist” reviewer.
2. Secondary review is performed by a functional specialist  
   * In some cases, a review may be necessary by individuals from both groups. 
   * The specialist will be responsible for recommending a third individual to perform the review if necessary (big changes, confusing stuff).
3. Third review is performed (optional)
   * Only done if recommended by the secondary review, or if the merger is concerned with the PR
   * If the secondary reviewer did not identify a particular person to perform the review, this would fall to the next individual in the PR Rotation

### Functional Specialist Groups

* UI: Alex, Spencer
* Backend: James, Aly
