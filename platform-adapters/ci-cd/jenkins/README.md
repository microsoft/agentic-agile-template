# Jenkins Adapter

A Declarative Pipeline with checkout, lint, test and story-verification stages.
Choose it for a repository built by a Jenkins Multibranch Pipeline.

**Verification level:** implemented starter; a target controller must validate
the Declarative syntax and observe positive and negative runs.

## Contents and Prerequisites

Copy [Jenkinsfile](Jenkinsfile) to the project root using
[quickstart.md](quickstart.md). The controller needs Declarative Pipeline and an
SCM integration suitable for the repository. Provide an isolated agent labeled
`linux` with Bash, Git and your project's toolchain. Commit the scripts in the
[gate contract](../README.md#gate-contract).

The template explicitly checks out `scm` once, serializes concurrent builds of
the same branch job and bounds run duration. It does not install plugins,
configure branch discovery, change script approvals or deploy anything.

## Execution Boundaries

Use a dedicated contribution agent and read-only SCM credentials. Do not run
unreviewed branch code on the controller, a shared trusted workspace or a node
with deployment credentials. Configure the SCM plugin's branch/PR discovery and
trust behavior deliberately; do not disable the Groovy sandbox or approve unsafe
scripts to make a contribution build pass.

For pull requests, configure the SCM source to build the provider's current
merge result, or require the source branch to be up-to-date before merge. A
successful build of a stale source head is not sufficient merge validation.

## Review Cycle

Publish the build status for the current merge result (or enforce an up-to-date
source branch) through your configured SCM integration and require it before
merge. Attach the tested revision and build URL to the PR's Review-Cycle Log,
then request one review for the complete batch. A human merges.

## Official References

- [Declarative Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Multibranch Pipelines](https://www.jenkins.io/doc/book/pipeline/multibranch/)
