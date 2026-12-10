# Jenkins Quickstart

1. Commit and locally exercise the scripts from the
   [gate contract](../README.md#gate-contract) using `bash -euo pipefail`.
2. Copy `platform-adapters/ci-cd/jenkins/Jenkinsfile` to `Jenkinsfile` at the
   derived project's root. Integrate with an existing pipeline rather than
   overwriting release stages or controller policy.
3. Ask the Jenkins maintainer to select an isolated Linux agent labeled `linux`
   and a read-only SCM connection. Create or update a Multibranch Pipeline that
   discovers the intended contribution branches and proposed revisions.
4. Validate the Declarative file with the target controller's Pipeline linter.
   Do not relax sandbox, trust or approval controls to run it. Confirm no
   privileged credentials are available to contributor code.
5. On an isolated test branch, observe success, each gate failing and a missing
   script. Confirm Jenkins reports failure and later stages do not mask it.
   Restore the scripts and record the successful revision and build URL.
6. Configure PR discovery to validate the current merge result, or require the
   source branch to be up-to-date before merge. Have a maintainer require that
   status through the SCM integration; a successful Jenkins build is not itself
   a repository merge policy.

## Review Cycle

Record the exact-revision build in the Review-Cycle Log, then request one review
for the batch. Keep verification at starter level until the controller and SCM
status checks have been exercised end-to-end.
