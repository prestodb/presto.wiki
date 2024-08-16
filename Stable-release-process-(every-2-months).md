1. create a release branch and increment the version in the master branch

Run this pipeline once.
https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-stable/

2. create release notes PR

run this script
https://github.com/prestodb/presto/blob/master/src/release/release-notes.sh
from repo root folder

this may take upto 2 weeks for reviews

The script may report an error message, however the PR may still be created.

The PR is against the master branch, we need to cherry-pick it into the release branch


3. publish maven and docker artifacts

These pipelines may be flaky.  If so, reach out to Linsong Wang.

https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docs/build?delay=0sec
https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docker-images/build?delay=0sec


4. publish docs website

https://ci.ahana.dev/job/oss-presto-release/job/presto-release-tools/job/pipeline-release-docs/build?delay=0sec
you need to create a PR from your fork



