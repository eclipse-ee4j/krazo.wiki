# Release Artifacts

This section describes how to release Eclipse Krazo artifacts to Maven Central.

## Notes

* A few steps are currently performed manually (like updating versions in `pom.xml` and creating tags). We may automate these steps later on to further simplify the process.
* Some steps in the release process require performing operations on staging repositories on the Sonatype OSSRH Nexus instance. You can either request access permissions for the corresponding group via the corresponding [JIRA issue](https://issues.sonatype.org/browse/OSSRH-45010) or use the existing "remote control" build jobs to perform these operations via Jenkins.

## Preparing the release

This step is currently performed manually. We may decide to integrate it into the Jenkins release job later on.

First define two environment variables. This will allow you to copy & paste the following commands:

    export RELEASE_VERSION="1.0.0-Beta1"
    export DEVELOP_VERSION="1.0.0-SNAPSHOT"

Switch to the branch, from which you want to do the release. This will typically be `master` from milestones and release branches like `release-1.0` for real relases.

    git checkout master

The release should be performed on a separate branch:

    git checkout -b release-tmp master

Now update the relevant versions in the `pom.xml`:

    mvn versions:set -DgenerateBackupPoms=false -DnewVersion=${RELEASE_VERSION}

Now verify that everything is fine:

* Use `git diff` to check that all version were updated
* Use `grep` to look if there are any SNAPSHOT dependencies left
* Verify that `spec.version` is set correctly in the parent pom.
* Maybe more?

Then commit the changes and tag the result:

    git commit -am "Preparing ${RELEASE_VERSION} release"
    git tag -a -m "${RELEASE_VERSION}" ${RELEASE_VERSION}

The next step is to update the version for the next development iteration:

    mvn versions:set -DgenerateBackupPoms=false -DnewVersion=${DEVELOP_VERSION}
    git commit -am "Preparing for next development iteration"

Then push the release branch to the upstream repository:

    git push upstream release-tmp --follow-tags

Now proceed with the next section.

## Running the release job

Now open our [Jenkins instance](https://ci.eclipse.org/krazo/).

In the first step you should check that there is no existing staging repository on Nexus. You can do this by running the [staging-list][staging-list] and inspecting the output or by manually logging into the [OSSRH Nexus server](https://oss.sonatype.org/).

Now run the [release](https://ci.eclipse.org/krazo/job/release/) job. The job expects the git tag to release as the only parameter. The job will checkout the corresponding tag, build the artifacts, sign them and upload them to a new Nexus staging repository.

If the job was successful, you should close the newly created staging repository. First run [staging-list][staging-list] again to obtain the repository id. Then run [staging-close][staging-close] and provide the repository id for the `REPO_ID` parameter. If you have a OSSRH account, you can also do this via the UI.

Now you can check the staging repository contents:

    https://oss.sonatype.org/content/repositories/${REPO_ID}

If you are performing real major/minor release and not a patch/RC/beta release, you must now first the release review before continuing with the next step.

To release the staging repository to Maven Central, start the [staging-release][staging-release] job and provide the repository ID as a parameter as already done for the close operation. The job will release the repository to Maven Central AND automatically drop it after that.

If anything goes wrong, you can drop the current staging repository using the [staging-drop][staging-drop] job and start over.

## Final steps

The last step is to merge the `release` branch into the `master` branch. Because we are using a protected branch, this can only be done via a pull request. So just create a pull request to integrate the `release` branch into the `master` branch.

Other things worth checking:

* Close/Update corresponding milestone on GitHub
* Update project page version metadata available [here](https://github.com/mvc-spec/www.mvc-spec.org/blob/master/conf/versions.json)


[staging-list]: https://ci.eclipse.org/krazo/job/staging-list/
[staging-close]: https://ci.eclipse.org/krazo/job/staging-close/
[staging-release]: https://ci.eclipse.org/krazo/job/staging-release/
[staging-drop]: https://ci.eclipse.org/krazo/job/staging-drop/