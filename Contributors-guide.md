
## Introduction

This page intends to help developers who want to contribute changes to LastChanges plugin.

## Jenkins plugin development

Following are the steps to help you understanding how Jenkins plugin development work:

* Read [Jenkins plugin developer docs](https://jenkins.io/doc/developer/) to get the general idea;
* [Run and debug the plugin locally](https://github.com/jenkinsci/last-changes-plugin#running-it-locally) to understand its mechanics.


## Plugin architecture

The architecture is almost the same for every Jenkins plugin.

[LastChangesPublisher](https://github.com/jenkinsci/last-changes-plugin/blob/master/src/main/java/com/github/jenkins/lastchanges/LastChangesPublisher.java)  is the entry point of the plugin. It holds plugin configuration (see it's member variables) and job execution (`perform` method).

The `frontend` is backed by jelly files on [resources directory](https://github.com/jenkinsci/last-changes-plugin/tree/master/src/main/resources/com/github/jenkins/lastchanges), for further info about jelly usage in Jenkins [see this](https://wiki.jenkins.io/display/JENKINS/Basic+guide+to+Jelly+usage+in+Jenkins) and [this doc](https://wiki.jenkins.io/display/JENKINS/Jelly+form+controls).

The page which shows the project diff is [located here](https://github.com/jenkinsci/last-changes-plugin/blob/master/src/main/resources/com/github/jenkins/lastchanges/LastChangesBuildAction/index.jelly). This page uses the [`buildChanges` published by the build](https://github.com/jenkinsci/last-changes-plugin/blob/0b726e9a3cba8f5283c8c05f1d30675aba1dd728/src/main/java/com/github/jenkins/lastchanges/LastChangesBuildAction.java#L12) to get the diff. It passes this diff to [diffToHtml here](https://github.com/jenkinsci/last-changes-plugin/blob/0b726e9a3cba8f5283c8c05f1d30675aba1dd728/src/main/resources/com/github/jenkins/lastchanges/LastChangesBuildAction/index.jelly#L42). 

[CommitRenderer](https://github.com/jenkinsci/last-changes-plugin/blob/master/src/main/java/com/github/jenkins/lastchanges/CommitRenderer.java) is responsible by [`commits` page](https://github.com/jenkinsci/last-changes-plugin/blob/master/src/main/resources/com/github/jenkins/lastchanges/LastChangesBuildAction/commit.jelly) which shows the diff of a single commit. The link to the commit page, passing a commit id as url param, [is here](https://github.com/jenkinsci/last-changes-plugin/blob/0b726e9a3cba8f5283c8c05f1d30675aba1dd728/src/main/resources/com/github/jenkins/lastchanges/LastChangesBuildAction/index.jelly#L128)  

The diff implementation itself is done [here](https://github.com/jenkinsci/last-changes-plugin/tree/master/src/main/java/com/github/jenkins/lastchanges/impl). Currently it expects a single repo, you may have to change it to support multiple one. I actually don't know if it is possible to create a single diff among different repositories.
 
## Adding a new feature

First thing to do before starting the development of a new feature [is to open an issue](https://github.com/jenkinsci/last-changes-plugin/issues) and discuss it. 

After that fork this repository and work on the feature and then file a pull request. 

A pre requisite for having the PR accepted is that the **build must be passing**, this implies that [plugin tests](https://github.com/jenkinsci/last-changes-plugin/tree/master/src/test/java/com/github/jenkins/lastchanges) must be green. 
