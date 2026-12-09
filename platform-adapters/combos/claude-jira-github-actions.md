# Combo: Claude Code + Jira + GitHub Actions

**Stack:** Claude Code · Jira · GitHub Actions
**Status:** Stub

## Adapters Used

- **Agent Tool:** [Claude Code](../agent-tools/claude/)
- **Issue Tracker:** [Jira](../issue-trackers/jira/)
- **CI/CD:** [GitHub Actions](../ci-cd/github-actions/)

## Quick Setup

1. Follow the [Claude quickstart](../agent-tools/claude/quickstart.md) in the
   derived project and customize its context and validation commands. Preserve
   the two-commit onboarding baseline.
2. Follow the [Jira quickstart](../issue-trackers/jira/quickstart.md). Verify the
   saved description and required project fields. Make the derived project's
   issue-first instructions identify Jira as the authoritative backlog rather
   than creating a duplicate GitHub issue for each story.
3. Follow the [GitHub Actions quickstart](../ci-cd/github-actions/quickstart.md).
   Commit the three project-owned gate scripts and integrate the workflow into
   the GitHub source repository.
4. Put the real Jira story link in the PR description and link the PR from the
   story. Do not assume a branch naming convention configures this linkage or
   updates Jira automatically.
5. Use one isolated contribution to verify the whole path: Jira scope and
   acceptance checks, Claude's file boundaries, exact-head CI failure/success
   and the human review gate. Have a maintainer require the observed CI checks.

## Verification

Record an example Jira work item, PR, head revision and run URLs, including each
gate failing and a missing script. Reopen the work item and inspect formatting
and blocker links. No hosted end-to-end adoption has been verified for this
combo; retain **Stub** status until evidence is supplied.

## Review Cycle

Follow the [Agentic Review Cycle](../../docs/agentic-review-cycle.md). Trigger the
team's configured reviewer only after the exact head passes validation; the
coding context does not itself install a Claude review integration. Retain
finding classes, origins, fix commits and run evidence in the PR's Review-Cycle
Log and link it from Jira. A human merges.

## Notes

Jira is the backlog authority and GitHub hosts source/PR checks. Retain the
originating prompt in Jira. Keep issue integrations and review credentials out
of untrusted contribution jobs. This guide neither configures services nor
changes permissions, creates accounts or enables deployment.
