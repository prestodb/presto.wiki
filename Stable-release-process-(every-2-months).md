## 1. Create a release branch and increment the version in the master branch

Run this pipeline once: https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-stable/

## 2. create release notes PR

Run this script your repo root folder: https://github.com/prestodb/presto/blob/master/src/release/release-notes.sh

Reviews may take up to 2 weeks to complete.

The script may report an error message, however the PR may still be created.

The PR is against the master branch, we need to cherry-pick it into the release branch once the master branch copy is merged.

## 3. publish maven and docker artifacts

These pipelines may be flaky.  If so, reach out to Linsong Wang.

https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docs/build?delay=0sec
https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docker-images/build?delay=0sec


## 4. publish docs website

https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docs/build?delay=0sec
you need to create a PR from your fork



