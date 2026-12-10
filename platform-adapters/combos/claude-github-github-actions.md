# Combo: Claude + GitHub Issues + GitHub Actions

**Stack:** [Claude](../agent-tools/claude) · [GitHub Issues](../issue-trackers/github) · [GitHub Actions](../ci-cd/github-actions/)
**Status:** Stub

## Adapters Used

- **Agent Tool:** [../agent-tools/claude](../agent-tools/claude)
- **Issue Tracker:** [../issue-trackers/github](../issue-trackers/github)
- **CI/CD:** [GitHub Actions](../ci-cd/github-actions/)

## Quick Setup

1. Follow the agent tool quickstart: [../agent-tools/claude/quickstart.md](../agent-tools/claude/quickstart.md)
2. Follow the issue tracker quickstart: [../issue-trackers/github/quickstart.md](../issue-trackers/github/quickstart.md)
3. Follow the [GitHub Actions quickstart](../ci-cd/github-actions/quickstart.md), including the project-owned scripts and failure checks.
4. Retain a real story, PR, proposed revision and successful/failed CI runs before claiming end-to-end verification.

## Review Cycle

Pattern: [Agentic Review Cycle](../../docs/agentic-review-cycle.md). Use the
reviewer configured for the repository only after a complete batch passes
validation on the pushed head. Read findings against the current head SHA and
record each round (findings H/M/L, classes, triage, fix commit) in the PR. The
Claude coding adapter does not itself configure a PR review integration.

## Notes

This is the original stack used to develop this template. It remains **Stub**
until an end-to-end downstream adoption is recorded; the CI/CD adapter's presence
alone is not evidence of hosted verification. Promotion requires the evidence
and maintenance commitment defined in the [status tiers](README.md#status-tiers).
