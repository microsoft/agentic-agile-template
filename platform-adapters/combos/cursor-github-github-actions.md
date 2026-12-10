# Combo: Cursor + GitHub Issues + GitHub Actions

**Stack:** [Cursor](../agent-tools/cursor) · [GitHub Issues](../issue-trackers/github) · [GitHub Actions](../ci-cd/github-actions/)
**Status:** Stub

## Adapters Used

- **Agent Tool:** [../agent-tools/cursor](../agent-tools/cursor)
- **Issue Tracker:** [../issue-trackers/github](../issue-trackers/github)
- **CI/CD:** [GitHub Actions](../ci-cd/github-actions/)

## Quick Setup

1. Follow the agent tool quickstart: [../agent-tools/cursor/quickstart.md](../agent-tools/cursor/quickstart.md)
2. Follow the issue tracker quickstart: [../issue-trackers/github/quickstart.md](../issue-trackers/github/quickstart.md)
3. Follow the [GitHub Actions quickstart](../ci-cd/github-actions/quickstart.md), including the project-owned scripts and failure checks.
4. Retain a real story, PR, proposed revision and successful/failed CI runs before claiming end-to-end verification.

## Review Cycle

Pattern: [Agentic Review Cycle](../../docs/agentic-review-cycle.md). Cursor does
not itself configure PR review on GitHub; use the reviewer configured for the
repository and request it once on the exact head after a validated batch. Read
findings from the PR threads for that head SHA, fix whole classes in the
configured Cursor interface, reply to and resolve each thread with the fix
commit, and record the round in the PR's review-cycle log.

## Notes

Use the configured Cursor interface with a structured story, and verify that its file boundaries and acceptance criteria are followed. Product capabilities and terminology can change; consult Cursor's current documentation rather than assuming a particular prompt or issue-integration feature.
