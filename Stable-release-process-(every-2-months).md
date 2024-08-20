## Step 1: Create a release branch and increment the version in the master branch

Run this pipeline once: https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-stable/

## Step 2: Create the release notes PR

Run this script your recently rebased repo root folder: https://github.com/prestodb/presto/blob/master/src/release/release-notes.sh

Reviews may take up to 2 weeks to complete.

The script may report an error message, however the PR may still be created.

The PR is against the master branch, we need to cherry-pick it into the release branch once the master branch copy is merged.

## Step 3: Publish Maven and Docker artifacts

These pipelines may be flaky.  If so, reach out to Linsong Wang.

https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docs/build?delay=0sec
https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docker-images/build?delay=0sec

## Step 4: Publish docs website

https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docs/build?delay=0sec
you need to create a PR from your fork

## Step 5: Finalize

Verify from Maven central that the artifacts have been uploaded there.  Verify from DockerHub that the images have been pushed.  Reach out to Ali to update the links in the website.