# Copilot Instructions

> This file provides GitHub Copilot with project-specific context. For the universal cross-agent entry point used by this project, see [`AGENTS.md`](../../../AGENTS.md).

## Project Description

<!-- Replace this with a 2-3 sentence description of your project. -->
<!-- Example: "A REST API for task management built with Node.js and Express. Uses PostgreSQL for storage and JWT for authentication." -->

[Describe your project here]

## Coding Style

<!-- Define the conventions Copilot should follow when generating code. -->

- **Language:** [e.g., TypeScript, Python, Go]
- **Formatting:** [e.g., Prettier with default config, Black for Python]
- **Naming:** [e.g., camelCase for variables, PascalCase for classes]
- **Imports:** [e.g., absolute imports only, group by stdlib/third-party/local]
- **Error handling:** [e.g., always use typed errors, never swallow exceptions]

## Testing Approach

<!-- Describe how tests should be written and organized. -->

- **Framework:** [e.g., Jest, pytest, Go testing]
- **Location:** [e.g., `__tests__/` directories alongside source, `tests/` at root]
- **Naming:** [e.g., `test_<function_name>`, `describe/it` blocks]
- **Coverage expectations:** [e.g., all public functions must have tests]

## File Structure

<!-- Describe the project layout so Copilot understands where things belong. -->

```
project-root/
├── src/              # Application source code
├── tests/            # Test files
├── docs/             # Documentation
├── .github/          # GitHub configuration
└── ...
```

## Key Conventions

<!-- List project-specific conventions that affect code generation. -->

- [e.g., "Use dependency injection for all service classes"]
- [e.g., "All API endpoints return JSON with {data, error, metadata} shape"]
- [e.g., "Database queries go through the repository layer, never called directly"]

## Review cycle

Full pattern: [docs/agentic-review-cycle.md](../docs/agentic-review-cycle.md).

- Fix whole classes of finding (allowlist over denylist, class-level regression test), not single instances.
- After any high-severity finding, review all open findings together, group by root cause, write one fix plan, then implement once.
- Batch: fix everything, run the full suite once, push, then request one exact-head review. Request it with `gh pr edit <pr> --add-reviewer @copilot`, or re-request Copilot in the PR UI after the push.
- Read review comments and threads against the head SHA you pushed; keep unresolved threads from earlier heads in triage until each is fixed, accepted, or deferred (outdated does not mean resolved).
- Stop when the reviewer reports no high or medium findings; record remaining low items instead of chasing them.
- Hygiene: never merge on the human's behalf; reply to and resolve each thread with the fix commit; confirm the commit has only intended files.

## What Not to Do

<!-- Explicit anti-patterns to avoid. -->

- [e.g., "Do not use `any` type in TypeScript"]
- [e.g., "Do not commit secrets or credentials"]
- [e.g., "Do not add dependencies without documenting the reason"]
- Do not start implementation without a corresponding story in the project's configured tracker. Every work request must be tracked.
- Do not discard the originating human prompt — capture it in the issue's "Originating Prompt" section or as a comment for retrospective use.
- Do not close, implement, or modify issues labeled `sample`. These are onboarding references (prefixed `[SAMPLE 1]`, `[SAMPLE 2]`), not actionable work items.
