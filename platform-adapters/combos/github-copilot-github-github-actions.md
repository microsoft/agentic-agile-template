# Combo: GitHub Copilot + GitHub Issues + GitHub Actions

**Stack:** [GitHub Copilot](../agent-tools/github-copilot) · [GitHub Issues](../issue-trackers/github) · [GitHub Actions](../ci-cd/github-actions/)
**Status:** Stub

## Adapters Used

- **Agent Tool:** [../agent-tools/github-copilot](../agent-tools/github-copilot)
- **Issue Tracker:** [../issue-trackers/github](../issue-trackers/github)
- **CI/CD:** [GitHub Actions](../ci-cd/github-actions/)

## Quick Setup

1. Follow the agent tool quickstart: [../agent-tools/github-copilot/quickstart.md](../agent-tools/github-copilot/quickstart.md)
2. Follow the issue tracker quickstart: [../issue-trackers/github/quickstart.md](../issue-trackers/github/quickstart.md)
3. Follow the [GitHub Actions quickstart](../ci-cd/github-actions/quickstart.md), including the project-owned scripts and failure checks.
4. Retain a real story, PR, proposed revision and successful/failed CI runs before claiming end-to-end verification.

## Review Cycle

Pattern: [Agentic Review Cycle](../../docs/agentic-review-cycle.md). Push the validated batch once, wait for GitHub Actions to pass on the exact head, then request Copilot code review via the PR reviewers (UI or `gh`); a re-request reviews the new head. Read findings from the PR review comments and threads for that head SHA, reply to and resolve each with the fix commit, and record the round in the PR's review-cycle log.

## Notes

This is an all-GitHub stack. Copilot, GitHub Issues, and GitHub Actions share the GitHub platform, which can reduce context switching. Verify the capabilities and permissions available in your Copilot license and repository configuration before relying on any product integration.
