# Azure DevOps Boards Quickstart

1. Read `platform-adapters/issue-trackers/azure-devops/agentic-story.md` and the
   [field mapping](README.md#work-type-and-field-mapping). Confirm the project's
   existing process, work type, area and permissions. Do not modify the process.
2. Create one example work item. Set its native Title and use the outline in
   Description. Paste rendered content or apply the editor's rich-text
   formatting if raw Markdown is not interpreted.
3. Replace prompts with exact file scope, ownership, observable acceptance checks
   and the original human request. Use the native Acceptance Criteria field if
   it exists; otherwise retain that section in Description, with one
   authoritative copy.
4. Add real blockers using supported relations and explicit links. Treat
   Parent/Child and iteration assignments as organization, not execution order.
5. Save and reopen the work item. Verify Scope, Acceptance Criteria, File
   Ownership, code paths and dependency links. Record the example's link.
   Reuse the verified content through an existing work-item template or copy
   mechanism; this file does not install a process or configure an integration.

## Review Cycle

Agree the stop condition in the work item and link the PR's exact-head
Review-Cycle Log from Discussion or a work-item link. Retain run evidence and
terminal finding dispositions, then follow the project's actual workflow after
the human delivery decision. Never infer delivery merely from a linked commit.
