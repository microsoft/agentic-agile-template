# Azure Pipelines Quickstart

1. Commit the three project-owned scripts required by the
   [gate contract](../README.md#gate-contract), and run them locally with
   `bash -euo pipefail`.
2. Copy `platform-adapters/ci-cd/azure-pipelines/azure-pipelines.yml` to
   `azure-pipelines.yml` at the project root. Preserve an existing pipeline by
   integrating its jobs rather than overwriting it.
3. Create a pipeline pointing at this YAML. Confirm access to the selected
   Linux pool and install the project's runtime in each job. Change the `main`
   branch filter if your default branch differs.
4. For Azure Repos Git, have a maintainer add a build-validation policy to the
   target branch. For external repositories, verify that the integration
   supports and actually runs the YAML `pr` trigger. Do not infer PR coverage
   from a successful default-branch build.
5. In an isolated test PR, exercise a success, each script failing and a missing
   script. Verify that all jobs in `Validate` run and failures block validation.
   Confirm each job logs the triggering revision from `Build.SourceVersion`.
   Require that revision to be the provider's current merge result, or require
   the source branch to be up-to-date before merge. Do not replace the pipeline
   revision with `System.PullRequest.SourceCommitId`. Restore the scripts, rerun
   and record the exact-revision run URL.

## Review Cycle

Attach the successful pipeline run to the PR's Review-Cycle Log, then request a
batched review. Keep privileged connections and deployment approvals out of
contribution validation. Only a human configures branch policies or merges.
