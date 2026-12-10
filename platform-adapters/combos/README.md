# Combos

A **combo** is a pre-assembled setup guide combining platform adapters for a
specific stack. It usually includes one adapter from each layer; use `none` for
CI/CD only when the combo intentionally documents another validation path. Its
status records whether end-to-end adoption has actually been verified:

- one **agent-tools** adapter (which AI coding agent)
- one **issue-trackers** adapter (which backlog/story tool)
- one **ci-cd** adapter (which pipeline system)

Combos provide one setup guide for a specific stack. All current combos are
**Stub**: use their steps as an outline, then verify every layer in your own
project before relying on the combination.

## Available Combos

| Combo File | Agent Tool | Issue Tracker | CI/CD | Status |
|------------|-----------|---------------|-------|--------|
| [`claude-github-github-actions.md`](claude-github-github-actions.md) | Claude Code | GitHub Issues | GitHub Actions | Stub |
| [`github-copilot-github-github-actions.md`](github-copilot-github-github-actions.md) | GitHub Copilot | GitHub Issues | GitHub Actions | Stub |
| [`cursor-github-github-actions.md`](cursor-github-github-actions.md) | Cursor | GitHub Issues | GitHub Actions | Stub |
| [`github-copilot-azure-devops-azure-pipelines.md`](github-copilot-azure-devops-azure-pipelines.md) | GitHub Copilot | Azure DevOps Boards | Azure Pipelines | Stub |
| [`claude-jira-github-actions.md`](claude-jira-github-actions.md) | Claude Code | Jira | GitHub Actions | Stub |
| [`cursor-linear-circleci.md`](cursor-linear-circleci.md) | Cursor | Linear | CircleCI | Stub |

> Five CI/CD starter adapters now exist. Use the [CI/CD adapter catalog](../ci-cd/README.md) to choose one, then follow that adapter's own quickstart and verify the hosted setup. The presence of adapter files is not sufficient to promote a combo from Stub.

## Review Cycle

Every combo carries a short **Review cycle** note on requesting and reading an exact-head review on its stack. The tool-neutral pattern (fix whole classes, batch review requests, stop condition, review-cycle log) is in [`docs/agentic-review-cycle.md`](../../docs/agentic-review-cycle.md). New combos should include the same note.

## Status Tiers

Every combo declares one of three status tiers:

### Maintained
The combo is **actively tested** against real projects by the core team or a designated maintainer. It has:
- End-to-end setup tested on a real repository
- At least one maintainer who reviews PRs touching this combo
- A known-working example project linked in the combo document
- Issues filed against it receive timely responses

Maintained status indicates active verification and an accountable maintainer;
it is not a guarantee of fitness for every production environment. Review the
documented constraints and configure the stack for your project.

### Community
The combo was **contributed and verified by a community member** but is not actively maintained by the core team. It has:
- Initial setup verified to work at time of contribution
- No guaranteed maintainer for ongoing updates
- May lag behind changes to the underlying adapters
- Issues may receive slower responses

Community combos are usable but require more caution. Verify against the latest adapter versions before adopting.

### Stub
The combo is a **placeholder** — the file exists to document intent but has not been fully implemented or tested. A Stub combo:
- May have incomplete setup steps
- Has not been verified end-to-end
- Exists to signal that this combination is on the roadmap
- Is open for community contributors to promote to Community or Maintained status

Stub combos should not be used in production teams without significant additional work.

## Filename Convention

Combo files follow a strict naming convention:

```
<agent-tool>-<issue-tracker>-<ci-cd>.md
```

Where:
- `<agent-tool>` is the slug of the agent-tools adapter directory (e.g., `claude`, `github-copilot`, `cursor`, `windsurf`, `cline`, `aider`)
- `<issue-tracker>` is the slug of the issue-trackers adapter directory (e.g., `github`, `jira`, `linear`, `azure-devops`)
- `<ci-cd>` is the slug of an existing ci-cd adapter (e.g., `github-actions`, `azure-pipelines`, `gitlab-ci`, `jenkins`, `circleci`)

**Examples:**
- `github-copilot-github-github-actions.md` — GitHub Copilot + GitHub Issues + GitHub Actions
- `claude-github-github-actions.md` — Claude Code + GitHub Issues + GitHub Actions
- `cursor-github-github-actions.md` — Cursor + GitHub Issues + GitHub Actions

Use `none` only if a combo intentionally omits CI/CD and documents how validation
is performed instead. All six current combos reference real adapter directories.

## Combo File Structure

Each combo file follows this structure (aligned with the shipped combo files in this directory and with `.github/contributor-templates/new-combo-story.md`):

```markdown
# Combo: <Agent Tool> + <Issue Tracker> + <CI/CD>

**Stack:** <agent-tool> · <issue-tracker> · <ci-cd>
**Status:** Maintained | Community | Stub

## Adapters Used
- [Agent Tool](../agent-tools/<adapter-name>/)
- [Issue Tracker](../issue-trackers/<adapter-name>/)
- [CI/CD](../ci-cd/<adapter-name>/)

## Quick Setup
Step-by-step instructions for configuring the three layers together.

## Notes
Integration-specific guidance, known limitations, and links to deeper docs.
```

> Optional sections (Prerequisites, Verification, Known Issues, Changelog) can be added by Community or Maintained combos as needed; they are not required for Stub combos.

## Adding a New Combo

1. Verify that adapters exist in all three layers. Use `none` only for intentionally omitted CI/CD, documenting the alternative validation path in Quick Setup.
2. Name the file using the `<agent-tool>-<issue-tracker>-<ci-cd>.md` convention.
3. Set status to **Stub** initially.
4. Fill in all sections of the combo file structure above.
5. Test the combo end-to-end on a real repository.
6. Update status to **Community** once verified.
7. Open a PR — include a link to the example repository used for testing.

A combo can be promoted from **Stub** to **Community** by any contributor who provides verification evidence. Promotion from **Community** to **Maintained** requires a maintainer to commit to ongoing responsibility.
