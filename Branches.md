### master 
* up to date with AppStore **V2.0.2**
* only merge from develop when a new version makes it into the AppStore
### develop 
* current development branch 
* All PR should be go towards develop
* PR from develop to master when AppStore Version is ready 
### single_library 
* last version before multi library was introduced 
(this is to be kept in case some developers do not wish to use the multi library version, since we are an open source community. No development is being continued on this branch though)
### multi_library_develop_for_bluefire 
* to be discontinued as soon as all PRs are cleared



### How-to submit a PR:
 
* Write code in a branch off of develop, indicate issue name & id within branch name branch_name_#12
* If developing in a fork, sync the forked develop branch with the upstream develop branch before creating the PR
* Submit pull request to develop, these should be reviewed and merged as needed
* When a PR has been submitted, post the link to the PR into the #development slack channel for others to know that there is something to review
* After the PR is reviewed and merged into develop, the feature branch should be deleted
* Once develop is ready for a new milestone, a pull request to master should be generated and a new Store build submitted
* Store version should be tagged under releases 
* Once store build is approved and live and of course by then all reviewing should have been done too.. The develop -> master PR should be merged. 
 
<img src="https://www.dropbox.com/s/do4jhceay9bqlzs/branches.png?dl=1" width="400px"/>