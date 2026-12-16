# CircleCI Quickstart

1. Commit and locally exercise the three scripts required by the
   [gate contract](../README.md#gate-contract) using `bash -euo pipefail`.
2. Copy `platform-adapters/ci-cd/circleci/config.yml` to `.circleci/config.yml`
   in the derived project. Integrate existing configuration instead of
   overwriting project jobs, contexts or approval steps.
3. Connect the repository through the intended VCS integration. Choose an
   approved executor image with the project toolchain. Keep validation jobs
   independent and free of deployment contexts.
4. Run the provider's config validator, or `circleci config validate` if the
   approved CLI is already installed. Confirm your project actually triggers
   the workflow for the contribution branches and PRs you intend to validate.
5. In an isolated test PR, test success, each gate failing and a missing script.
   Restore the scripts and save the workflow URL for the exact proposed revision.
   For a GitHub merge queue, configure the GitHub App trigger for pushes to
   merge-queue branches and verify the checks run on those revisions. Otherwise,
   have a maintainer require the PR branch to be up-to-date before merge, or
   verify that the integration runs checks on the current merge result. Require
   all three reported check contexts and verify fork builds receive no
   privileged secrets.

## Review Cycle

Link the successful workflow and revision in the Review-Cycle Log before
requesting a batched review. Copying the YAML does not assert hosted validation,
configure required checks or authorize a merge.
