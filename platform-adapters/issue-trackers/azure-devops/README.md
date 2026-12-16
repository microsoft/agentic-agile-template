# Azure DevOps Boards Adapter

A work-item description template and process-aware field mapping for Azure
Boards. It preserves the story contract without changing the project's process.

**Verification level:** implemented starter; verify saved rendering, fields and
relations in the target project.

## Contents and Prerequisites

Use [agentic-story.md](agentic-story.md) as authoring content and follow
[quickstart.md](quickstart.md). You need permission to create/edit work items in
the chosen project and area.

The file is not a process-template import, REST payload or automatically loaded
configuration. Azure Boards rich-text fields may need rendered content or manual
formatting rather than raw Markdown. Verify the saved work item. Do not send
Markdown as an assumed HTML/API field value.

## Work Type and Field Mapping

Select the work type for the project's existing process:

| Process | Typical backlog work type |
|---------|---------------------------|
| Agile | User Story |
| Scrum | Product Backlog Item |
| Basic | Issue |
| CMMI | Requirement |

| Story information | Azure Boards representation |
|-------------------|-----------------------------|
| Summary / Objective | Native Title |
| Originating Prompt | Description section preserving the actual request |
| Scope, interfaces, constraints | Description sections |
| Acceptance Criteria | Native Acceptance Criteria if present; otherwise Description section |
| File Ownership | Description table or list of exact paths |
| Dependencies | Predecessor/Successor relations when supported, plus explicit blocker links |
| Wave | Description section; optional existing tag or iteration |
| Review Cycle | Description stop condition; link the PR Review-Cycle Log in Discussion or a work-item link |

Field availability and states depend on the selected process and customization.
Use the configured values rather than assuming `Done` or requiring a new custom
field. Parent/Child links group work; they do not establish blocking dependencies.
Keep acceptance criteria authoritative in one field, not duplicated out of sync.

## Review Cycle

Link observed validation and the exact proposed revision to the work item. Keep
the full findings log in the PR. Follow the configured workflow only after the
human delivery decision; a linked branch is not evidence that work is complete.

## Official References

- [Work items and processes](https://learn.microsoft.com/en-us/azure/devops/boards/work-items/about-work-items?view=azure-devops)
- [Work-item field reference](https://learn.microsoft.com/en-us/azure/devops/boards/work-items/guidance/work-item-field?view=azure-devops)
