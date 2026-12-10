# Combo: GitHub Copilot + Azure DevOps Boards + Azure Pipelines

**Stack:** GitHub Copilot · Azure DevOps Boards · Azure Pipelines
**Status:** Stub

## Adapters Used

- **Agent Tool:** [GitHub Copilot](../agent-tools/github-copilot/)
- **Issue Tracker:** [Azure DevOps Boards](../issue-trackers/azure-devops/)
- **CI/CD:** [Azure Pipelines](../ci-cd/azure-pipelines/)

## Quick Setup

1. Follow the [Copilot quickstart](../agent-tools/github-copilot/quickstart.md)
   in the derived project. Customize its context, scope and validation commands;
   keep the two-commit onboarding baseline.
2. Follow the [Boards quickstart](../issue-trackers/azure-devops/quickstart.md).
   Use the project's actual process/work type. While customizing the derived
   context, make its issue-first rules name Boards as the authoritative backlog;
   do not create duplicate issues in another tracker.
3. Follow the [Azure Pipelines quickstart](../ci-cd/azure-pipelines/quickstart.md).
   Commit the three reviewed validation scripts and integrate the YAML.
4. Confirm the source repository provider. Azure Repos Git needs a build-validation
   branch policy; a YAML `pr` trigger is not enough. For an external repository,
   verify the supported PR trigger and required status policy.
5. Link one real work item, contribution branch, PR and exact-revision pipeline
   run. Verify the work item's scope matches the proposed files, each failed
   gate blocks validation, and a successful run does not bypass human review.

## Verification

Save the example work-item link, PR, proposed revision and successful/failed run
evidence. Reopen the saved work item to check rendering and relations. No hosted
end-to-end adoption has been verified for this combo; keep **Stub** status until
that evidence exists.

## Review Cycle

Follow the [Agentic Review Cycle](../../docs/agentic-review-cycle.md). Review the
exact proposed head after the pipeline passes, fix classes in a batch and retain
the Review-Cycle Log in the PR, with a link from Boards. Select a reviewer
available on the source repository provider; using Copilot to code does not
itself configure a PR review integration. A human merges.

## Notes

The source host, backlog and pipeline are separate choices. Do not assume
GitHub-only PR commands work against Azure Repos. Use existing authorized
connections and ordinary project permissions; this guide installs no services,
changes no access and grants no deployment credentials to contribution code.
