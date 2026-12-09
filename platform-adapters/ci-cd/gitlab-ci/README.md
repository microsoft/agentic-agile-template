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

## Execution Boundaries

Do not attach protected variables, deployment credentials or privileged runners
to unreviewed fork pipelines. Review GitLab's fork-pipeline behavior before
running a fork's pipeline in the parent project. The template does not change
project settings or mark pipeline success as an automatic merge approval.

## Review Cycle

Require a passing pipeline on the MR's proposed revision through project merge
checks. Record the pipeline URL and revision in the Review-Cycle Log; request one
review for each validated batch. A human merges.

## Official References

- [CI/CD YAML syntax](https://docs.gitlab.com/ci/yaml/)
- [Merge-request pipelines and forks](https://docs.gitlab.com/ci/pipelines/merge_request_pipelines/)
