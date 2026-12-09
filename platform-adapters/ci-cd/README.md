# CI/CD Adapters

CI/CD adapters run a project's reviewed validation commands on the commit being
proposed. They do not depend on a particular agent or issue tracker.

## Available Adapters

| Adapter | Target path in a derived project | Verification level |
|---------|----------------------------------|--------------------|
| [GitHub Actions](github-actions/) | `.github/workflows/agentic-ci.yml` | Starter; hosted adoption required |
| [Azure Pipelines](azure-pipelines/) | `azure-pipelines.yml` | Starter; hosted adoption required |
| [GitLab CI/CD](gitlab-ci/) | `.gitlab-ci.yml` | Starter; hosted adoption required |
| [Jenkins](jenkins/) | `Jenkinsfile` | Starter; controller validation required |
| [CircleCI](circleci/) | `.circleci/config.yml` | Starter; hosted adoption required |

Each adapter has a README, a target-named pipeline file and a quickstart. A starter
is implemented but is not a claim of successful execution in your hosted project.

## Gate Contract

Before enabling a pipeline, commit these three Bash scripts in your project:

| Script | Responsibility |
|--------|----------------|
| `.ci/lint.sh` | Install or verify the required toolchain, then run the project's lint/format checks |
| `.ci/test.sh` | Install or verify the required toolchain, then run the project's tests |
| `.ci/verify-story.sh` | Run reviewed, executable acceptance checks and any story-link/file-scope checks your project requires |

The templates invoke each script with `bash -euo pipefail`. Missing files,
undefined variables, failed commands and failed pipelines are errors, not skips.
Scripts must propagate failures; do not use unconditional success or `|| true`.
Keep each gate independently runnable: jobs may have separate checkouts.

The scripts are an adoption prerequisite, not generated placeholders. Write them
for your project's stack and lock dependency versions. Choose a runner or image
that provides that toolchain; the default templates assume Linux with Bash.
No package installation, deployment or service provisioning is performed here.

A passing source-branch run alone does not prove that the proposed merge works
with the current target branch. Before requiring these checks, configure either
the provider to validate the current merge result (including merge-queue
revisions where used), or the repository to require the source branch to be
up-to-date before merge. A stale source-head check must not satisfy the merge
gate.

**Story verification is code, not text execution.** Never fetch a story
description, PR body, title or comment and execute it as a shell command. Review
acceptance checks in `.ci/verify-story.sh` like any other code. Keep the originating
prompt and file ownership in the story and retain a link to the run as evidence.
The template does not claim to infer acceptance or validate arbitrary prose.

## Adoption and Failure Checks

Run the three script commands locally before enabling CI. In an isolated test
branch, make each gate fail in turn and confirm the provider reports failure.
Remove one script and confirm that missing validation is a failed run. Restore
the scripts, rerun on the exact proposed commit, and record the run URL.

Pipeline success alone does not block a merge: a maintainer must configure
required status checks, branch/build policies or the provider's equivalent.
Exercise a target-branch update after a successful source-head run and confirm
that merge is blocked until the new merge result passes or the source branch is
updated and revalidated.
Do not mark the starter as verified until both successful and failed runs have
been observed in the target service. Each branch in a parallel implementation
wave gets its own validation; the pipeline does not schedule or merge waves.

## Execution Boundaries

PR code and its scripts are untrusted until reviewed. Use isolated runners and
read-only checkout credentials. Do not expose deployment secrets, privileged
service connections or trusted shared workspaces to contributions from forks.
Follow the provider's fork and branch-policy controls; the templates do not
change permissions. Keep deployment and release approval in a separate pipeline.

## Review Cycle

Run all gates on the exact head before requesting one review for the complete
batch. Record finding classes, origin, fix commits and run evidence in the
[Review-Cycle Log](../../docs/agentic-review-cycle.md). A human merges after the
agreed stop condition; these pipelines neither approve nor merge.
