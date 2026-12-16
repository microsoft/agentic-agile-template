# Jira Adapter

A story-description template and field mapping for teams using Jira. It preserves
the Agentic-Agile story contract without requiring custom fields, automation or a
particular agent.

**Verification level:** implemented starter; verify rendering and workflow
behavior in your Jira project before adoption.

## Contents and Prerequisites

- [agentic-story.md](agentic-story.md) supplies the description content.
- [quickstart.md](quickstart.md) describes manual adoption and verification.
- You need permission to create and edit work in the chosen Jira project.

The Markdown file is an authoring artifact, not an automatically discovered Jira
configuration or an API payload. Jira editors and integrations differ. Paste the
content into the description, apply the editor's formatting where needed and
check the saved result. Do not send raw Markdown as an Atlassian Document Format
payload.

## Field Mapping

| Story information | Jira representation |
|-------------------|---------------------|
| Summary / Objective | Native Summary |
| Originating Prompt | Description section; retain the actual request |
| Scope and interfaces | Description section with exact file paths |
| Acceptance Criteria | Description checklist, or an existing team field |
| Negative Constraints | Description section |
| File Ownership | Description table or list |
| Dependencies | Configured work-item links, plus explicit description links |
| Wave | Description section; optional existing label |
| Review Cycle | Description stop condition and link to the PR Review-Cycle Log |

Use a Story work type if enabled, otherwise the team's appropriate work type.
Keep an epic/parent association separate from actual blocking dependencies.
Respect the project's configured workflow and required fields; do not invent
state names or request administrative changes just to adopt this template.

## Review Cycle

Keep review findings and the authoritative log in the PR. Link its exact revision
and validation evidence from the Jira work item. Do not mark delivered work done
while the human review/merge gate is still pending.

## Official Reference

[Jira issue fields and creation metadata](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/)
documents field contracts, including the distinction between description content
and API representations. This adapter uses manual authoring, not that API.
