# Release Artifacts

This section describes how to release Eclipse Krazo artifacts to Maven Central.

## Notes

* A few steps are currently performed manually (like updating versions in `pom.xml` and creating tags). We may automate these steps later on to further simplify the process.
* Some steps in the release process require performing operations on staging repositories on the Sonatype OSSRH Nexus instance. You can either request access permissions for the corresponding group via the corresponding [JIRA issue](https://issues.sonatype.org/browse/OSSRH-45010) or use the existing "remote control" build jobs to perform these operations via Jenkins.

## Preparing the release

This step is currently performed manually. We may decide to integrate it into the Jenkins release job later on.

**Important:** Make sure that your local `master` branch is up to date with the upstream branch before starting the process.

First define two environment variables. This will allow you to copy & paste the following commands:

    export RELEASE_VERSION="1.0.0-Beta1"
    export DEVELOP_VERSION="1.0.0-SNAPSHOT"

The release should be performed on a separate branch:

    git checkout -b release master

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

    git push upstream release --follow-tags

Now proceed with the next section.
