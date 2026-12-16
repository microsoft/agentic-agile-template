# Jira Quickstart

1. Read `platform-adapters/issue-trackers/jira/agentic-story.md` and the
   [field mapping](README.md#field-mapping). Select the intended Jira project and
   an enabled work type. No custom field or workflow changes are required.
2. Create one draft/example work item in that project. Set the native Summary
   and use `agentic-story.md` as the description outline. Apply rich-text
   formatting manually if the editor does not preserve the pasted Markdown.
3. Replace authoring prompts with exact scope, owned paths and executable
   acceptance checks. Preserve the actual originating request. Use configured
   work-item links for real blockers, not simply the same epic.
4. Save and reopen the work item. Verify Scope, Acceptance Criteria and File
   Ownership are readable; lists and code paths are retained; and dependency
   links resolve. If an existing team field holds criteria, keep one
   authoritative copy and link to it.
5. Reuse the verified description through your project's existing template or
   copy mechanism. Do not assume this file installs a Jira automation rule or
   changes permissions. Record the example work-item link as adoption evidence.

## Review Cycle

Agree the stop condition in the story and link the PR's exact-head Review-Cycle
Log. Update the work item using its actual workflow only after validation and the
human merge decision, rather than treating an agent response as delivery.
