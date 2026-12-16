# GitLab CI/CD Adapter

A pipeline with lint, test and story-verification stages for merge requests and
the default branch. Choose it for a repository hosted in GitLab.

**Verification level:** implemented starter; run CI Lint and positive/negative
builds in the target GitLab project before adoption.

## Contents and Prerequisites

Copy [.gitlab-ci.yml](.gitlab-ci.yml) to the project root using
[quickstart.md](quickstart.md). A Docker-capable runner and the three scripts in
the [gate contract](../README.md#gate-contract) are required. The default Debian
image supplies Bash, not your application's runtime; choose an approved image
with the toolchain your scripts require.

The workflow creates merge-request pipelines and default-branch push pipelines.
It intentionally does not create ordinary feature-branch push pipelines, avoiding
duplicate validation after an MR opens. Each job has a separate checkout.

The YAML alone does not ensure the MR pipeline tests the merged result. On
GitLab Premium or Ultimate, enable merged results pipelines (or merge trains) in
project settings and require that pipeline to pass. When that feature is
unavailable, require the source branch to be up-to-date before merge. GitLab can
fall back to a standard MR pipeline when merge conflicts prevent a merged
results pipeline; resolve conflicts and validate the updated result before
merging.

## Execution Boundaries

Do not attach protected variables, deployment credentials or privileged runners
to unreviewed fork pipelines. Review GitLab's fork-pipeline behavior before
running a fork's pipeline in the parent project. The template does not change
project settings or mark pipeline success as an automatic merge approval.

## Review Cycle

Require a passing merged-results/merge-train pipeline, or require the source
branch to be up-to-date before merge. Record the pipeline URL and tested
revision in the Review-Cycle Log; request one review for each validated batch.
A human merges.

## Official References

- [CI/CD YAML syntax](https://docs.gitlab.com/ci/yaml/)
- [Merge-request pipelines and forks](https://docs.gitlab.com/ci/pipelines/merge_request_pipelines/)
- [Merged results pipelines](https://docs.gitlab.com/ci/pipelines/merged_results_pipelines/)
