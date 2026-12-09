# CircleCI Adapter

A CircleCI 2.1 workflow with independent lint, test and story-verification jobs.
Choose this adapter for repositories connected to CircleCI.

**Verification level:** implemented starter; native config validation and hosted
positive/negative runs are adoption requirements.

## Contents and Prerequisites

Copy [config.yml](config.yml) to `.circleci/config.yml` using
[quickstart.md](quickstart.md). A connected project, Docker execution and the
scripts from the [gate contract](../README.md#gate-contract) are required.

The `cimg/base:stable` executor provides a Linux base with Bash, not an application
toolchain contract. Choose your organization's approved runtime image or add
setup to every job. Pin the selected image version/digest according to project
policy. Jobs have separate checkouts and no deployment contexts.

## Execution Boundaries

Keep checkout access read-only and do not share secrets or privileged contexts
with fork builds. Configure the project's trigger and fork behavior for the VCS
integration actually in use; connecting a repository does not prove that every
intended PR is covered. This file does not change project permissions.

## Review Cycle

Have a maintainer require all three job checks before merge. Record the workflow
URL and revision in the PR's Review-Cycle Log, then request one review per batch.
No automatic approval or merge is performed.

## Official Reference

[Configuration reference](https://circleci.com/docs/reference/configuration-reference/)
defines executors, jobs, steps and workflows.
