# GitHub Actions Adapter

A Linux validation workflow with independent lint, test and story-verification
jobs. Choose this adapter when the repository uses GitHub Actions.

**Verification level:** implemented starter; local structure and command-contract
checks do not substitute for a run in your repository.

## Contents and Prerequisites

- [agentic-ci.yml](agentic-ci.yml) is copied to `.github/workflows/agentic-ci.yml`.
- [quickstart.md](quickstart.md) covers installation and failure verification.
- Commit the three scripts in the [gate contract](../README.md#gate-contract).
  GitHub-hosted Linux runners and Actions must be enabled for the repository.

The workflow uses `pull_request`, not `pull_request_target`, and a read-only
contents permission. Checkout does not persist credentials. No secrets,
deployments or write APIs are used. The checkout action is pinned to an approved
commit SHA. Each job uses the event revision: GitHub's pull-request merge ref,
the merge-group commit when a PR enters a merge queue, or the event SHA for push
and manual runs. Do not override these refs with the source head.

## Review Cycle

Require all three checks on the current merge result (and merge-group commit
when using a merge queue) before requesting a batched review. Copy the run URL
to the PR's Review-Cycle Log. A human configures required status checks and
merges; this workflow does neither.

## Official Reference

[Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
defines events, permissions, concurrency, jobs and steps.
