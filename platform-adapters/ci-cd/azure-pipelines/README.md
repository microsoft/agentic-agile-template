# Azure Pipelines Adapter

A YAML validation stage with independent lint, test and story-verification jobs.
Use it with a repository connected to Azure Pipelines.

**Verification level:** implemented starter; validate it in your own pipeline
before requiring it.

## Contents and Prerequisites

Copy [azure-pipelines.yml](azure-pipelines.yml) to the project root and follow
[quickstart.md](quickstart.md). Commit the scripts in the
[gate contract](../README.md#gate-contract). The project needs a Linux agent pool
with Bash and the toolchain used by those scripts.

The template has no service connections, secret variables or deployment stages.
Checkout does not persist credentials. Configure job authorization and fork
build settings in the project so unreviewed code cannot access privileged
resources. Pipeline YAML does not set project permissions.

Each job validates the revision checked out for the pipeline and verifies that
it matches `Build.SourceVersion`; it does not rewind a PR build to
`System.PullRequest.SourceCommitId`. Azure Pipelines' GitHub PR validation uses
the synthetic merge commit, so its checks cover the source and target together.
For any integration that does not provide a current merge-result revision,
require the source branch to be up-to-date before merge. Full history is fetched
for the pipeline checkout and each job logs the validated revision.

## Trigger and Merge Policy

The YAML `pr` trigger applies to supported external repository integrations.
For Azure Repos Git, configure a build-validation branch policy instead; YAML
`pr` triggers do not enable PR validation there. A maintainer must make the
validation pipeline required. Deployment approvals belong in a separate pipeline.

## Review Cycle

Require the successful `Validate` stage for the current merge result, or enforce
an up-to-date source branch before merge when the integration validates only the
source head. Confirm the logged SHA matches the triggering revision, record the
pipeline run URL in the PR's Review-Cycle Log, and request one review for the
complete batch. A human merges.

## Official References

- [YAML schema](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/?view=azure-pipelines)
- [GitHub PR validation and synthetic merge commits](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/github?view=azure-devops)
- [Bitbucket Cloud PR validation](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/bitbucket?view=azure-devops)
- [Predefined PR variables](https://learn.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops)
- [Checkout depth](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/steps-checkout?view=azure-pipelines)
- [PR triggers and repository support](https://learn.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/pr?view=azure-pipelines)
- [Build-validation branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies?view=azure-devops&tabs=browser#build-validation)
