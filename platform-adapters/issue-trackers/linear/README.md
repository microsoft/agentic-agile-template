# Linear Adapter

A reusable issue-description outline for Linear teams. It keeps scope,
acceptance criteria and file ownership visible without coupling the tracker to
an agent or pipeline.

**Verification level:** implemented starter; verify the saved issue and template
in your workspace before adoption.

## Contents and Prerequisites

Use [agentic-story.md](agentic-story.md) as description content and follow
[quickstart.md](quickstart.md). You need permission to create issues in the
chosen Linear team; team/workspace template management depends on your role.

This file does not automatically install a Linear template, create labels or
configure an integration. Use the existing UI to create a team template if
available, or copy the description when creating an issue.

## Field Mapping

| Story information | Linear representation |
|-------------------|-----------------------|
| Summary / Objective | Native issue title |
| Originating Prompt | Description section with the actual request |
| Scope, interfaces, constraints | Description sections |
| Acceptance Criteria | Description checklist with observable outcomes |
| File Ownership | Description table or list of exact paths |
| Dependencies | Blocking/blocked-by issue relations; explicit description links |
| Wave | Description section; optional existing label or cycle |
| Review Cycle | Description stop condition and link to the PR Review-Cycle Log |

A project, cycle or parent issue groups work; it is not proof of a dependency or
completion. Use the team's configured statuses rather than assuming a particular
workflow. Do not let an automatic PR status integration substitute for acceptance
verification and the human delivery decision.

## Review Cycle

The authoritative review log stays in the PR. Link the proposed revision,
validation evidence and terminal finding dispositions from the Linear issue.
Keep work pending until its configured review/merge gate is satisfied.

## Official Reference

[Issue templates](https://linear.app/docs/issue-templates)
describes team/workspace template creation and use.
