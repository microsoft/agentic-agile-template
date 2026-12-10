# Combo: Cursor + Linear + CircleCI

**Stack:** Cursor · Linear · CircleCI
**Status:** Stub

## Adapters Used

- **Agent Tool:** [Cursor](../agent-tools/cursor/)
- **Issue Tracker:** [Linear](../issue-trackers/linear/)
- **CI/CD:** [CircleCI](../ci-cd/circleci/)

## Quick Setup

1. Follow the [Cursor quickstart](../agent-tools/cursor/quickstart.md) and
   customize the derived project's context and validation commands. Keep the
   two-commit onboarding baseline.
2. Follow the [Linear quickstart](../issue-trackers/linear/quickstart.md). Verify
   the issue outline in the intended team. Make the derived project's issue-first
   rules name Linear as the backlog authority; avoid duplicate tracker records.
3. Follow the [CircleCI quickstart](../ci-cd/circleci/quickstart.md). Commit all
   three gate scripts and choose an approved executor with the project toolchain.
4. Verify the configured VCS integration triggers all three jobs for the intended
   contribution branches/PRs, including forks where applicable. Link the real
   Linear issue from the PR and the PR from the issue.
5. Exercise one isolated story end-to-end: Cursor respects exact file ownership,
   each failed/missing gate fails CI, restored gates pass on the proposed
   revision, and the human review gate remains required.

## Verification

Retain the Linear issue, PR, revision and successful/failed workflow URLs as
adoption evidence. Reopen the saved issue to verify formatting and blocking
relations. No hosted end-to-end adoption has been verified; this combo remains
**Stub**, not Community or Maintained.

## Review Cycle

Follow the [Agentic Review Cycle](../../docs/agentic-review-cycle.md). Run the
complete gate batch on the proposed revision before requesting a review through
the source host's configured reviewer. Keep the Review-Cycle Log in the PR and
link it from Linear; do not infer a clean review from CI alone. A human merges.

## Notes

Cycles and parent issues organize work but do not imply dependencies or delivery.
If a PR integration changes Linear status, verify it matches the team's actual
acceptance policy. Do not expose privileged CircleCI contexts to contribution
code. This guide configures no hosted resources or permissions.
