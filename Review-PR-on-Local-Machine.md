# Reviewing / Testing Pull Request
### Bring down pull request to your local computer to view and test

_review comments on PR to understand PR purpose is and what to test for_

_in your project folder..._


1. Switch to local master and pull down recent changes

     `git checkout master`

     `git pull origin master`

2.  Download branch

     `git fetch origin pull/ID/head:BRANCHNAME`

3.  Switch to branch

      `git checkout BRANCHNAME`

4.  run npm install (if any new modules were placed in package.json)

      `npm install`

5.  run the app, view code and test all applicable functionality in browser

**if a teammate pushes to the branch while you're in the process of reviewing, you'll need to locally pull new changes**

     git pull origin [branch-name]

On github, review and comment on the code as necessary.  After any comments are resolved, the pull request can be approved and merged (rebase).

**merge conflicts**
* if changes were made to the same areas in a file a merge conflict will occur
* review each file noted as a conflict
* make changes as necessary, and
* remove commenting markers, then
* mark as resolved in upper right corner
