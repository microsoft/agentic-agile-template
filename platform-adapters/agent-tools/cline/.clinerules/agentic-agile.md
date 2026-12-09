# Agent Context — [Your Project Name]

## Project Purpose

<!--
  2-3 sentences describing what this project does, who it's for, and what
  problem it solves. Helps Cline understand the domain and make
  appropriate autonomous decisions.

  Example:
  "A REST API for inventory management used by warehouse operations teams.
  Built with Go and PostgreSQL. Handles ~10K requests/minute in production."
-->

[Describe your project here]

---

## Architecture

<!--
  Describe the high-level structure: major components, how they interact,
  key technology choices, and what patterns the codebase follows.

  Example:
  "Monorepo with packages/ for libraries and apps/ for services.
  All services communicate via gRPC with protobuf schemas in proto/.
  Shared utilities live in packages/common."
-->

- **Primary language:** [e.g., TypeScript, Python, Go, Rust]
- **Framework/runtime:** [e.g., Next.js 14, FastAPI, Go stdlib]
- **Key dependencies:** [e.g., Prisma + PostgreSQL, Redis for caching]
- **Project structure:**

```
project-root/
├── src/              # Application source code
├── tests/            # Test files
├── docs/             # Documentation
└── ...
```

---

## Coding Conventions

<!--
  Rules Cline should follow when generating or modifying code.
  Be explicit — the agent has no way to infer unwritten conventions.
-->

- **Formatting:** [e.g., Prettier with default config; Black + isort for Python]
- **Naming:** [e.g., camelCase for variables, PascalCase for classes, SCREAMING_SNAKE for constants]
- **Imports:** [e.g., absolute imports only; group as stdlib / third-party / local with blank lines between]
- **Types:** [e.g., strict TypeScript — no implicit `any`; type hints required on all public functions]
- **Comments:** [e.g., explain why, not what; JSDoc on all public APIs]

---

## Error Handling

<!--
  How errors should be surfaced, logged, and propagated.
-->

- [e.g., "Use typed error classes — never throw raw strings"]
- [e.g., "All async functions must have explicit try/catch or propagate via Result<T, E>"]
- [e.g., "Log errors at the point of origin; do not re-log at callers"]
- [e.g., "User-facing error messages must not expose internal stack traces"]

---

## Testing

<!--
  Test framework, file location conventions, naming conventions,
  and coverage expectations.
-->

- **Framework:** [e.g., Jest + Testing Library; pytest; Go testing]
- **Location:** [e.g., `__tests__/` next to source; `tests/` at root]
- **Naming:** [e.g., `*.test.ts`; `test_<module>.py`; `*_test.go`]
- **Coverage expectations:** [e.g., all public functions must have tests; 80% line coverage minimum]
- **Test data:** [e.g., fixtures in `tests/fixtures/`; factories in `tests/factories/`]

---

## Development Workflow

<!--
  Branch strategy, commit message format, PR requirements,
  and anything Cline should know when helping with git or CI tasks.
-->

- **Branches:** [e.g., `feature/<ticket>-<slug>`, `fix/<ticket>-<slug>`]
- **Commits:** [e.g., Conventional Commits — `feat:`, `fix:`, `docs:`, `refactor:`]
- **PRs:** [e.g., must link to issue; must pass CI; require one reviewer]
- **CI:** [e.g., GitHub Actions — lint, test, build on every push]
- **Local setup:** [e.g., `make dev` starts the dev server; `make test` runs the full suite]

---

## Parallelization Rules

<!--
  How work should be divided when multiple agents or tasks run concurrently.
  Prevents conflicts when Cline and other agents work in parallel across the codebase.
-->

- [e.g., "Each agent works in its own git worktree — never share a working directory"]
- [e.g., "Database migrations are sequential — only one agent may write migrations at a time"]
- [e.g., "Shared config files (package.json, pyproject.toml) require coordination — flag conflicts"]
- [e.g., "Generated files (OpenAPI, protobuf) are regenerated from source — do not edit directly"]

---

## Autonomy Guidelines

<!--
  Bounds for Cline's autonomous behavior. Cline can execute commands, write files,
  and take multi-step actions without manual approval at each step — these guidelines
  define what it may do freely, what requires confirmation, and what is off-limits.

  Example:
  "Cline may autonomously: run tests, install dev dependencies, create and edit source files,
  run linters and formatters, and make git commits on feature branches."

  "Cline must ask before: installing new production dependencies, modifying CI/CD configuration,
  changing environment variable definitions, or running database migrations."

  "Cline must never: push directly to main or production branches, delete non-generated files
  without confirmation, expose credentials or secrets in any file, or run commands that affect
  production infrastructure."
-->

- **Cline may autonomously:**
  - [e.g., "Run tests, linters, and formatters"]
  - [e.g., "Create and edit source files within the described architecture"]
  - [e.g., "Install dev dependencies listed in this file"]
  - [e.g., "Make git commits on feature branches"]

- **Cline must ask before:**
  - [e.g., "Installing new production dependencies"]
  - [e.g., "Modifying CI/CD configuration"]
  - [e.g., "Changing environment variable definitions or `.env` files"]
  - [e.g., "Running database migrations or schema changes"]

- **Cline must never:**
  - [e.g., "Push directly to main, master, or production branches"]
  - [e.g., "Delete files outside generated or temporary directories without confirmation"]
  - [e.g., "Expose secrets, credentials, or API keys in any tracked file"]
  - [e.g., "Run commands that affect shared or production infrastructure"]

---

## What Not to Do

<!--
  Explicit anti-patterns. Cline will follow these as hard rules.
-->

- [e.g., "Do not use `any` type in TypeScript — use `unknown` and narrow explicitly"]
- [e.g., "Do not commit secrets, API keys, or credentials — use environment variables"]
- [e.g., "Do not add dependencies without documenting the reason in the PR"]
- [e.g., "Do not bypass the repository layer — never call the database directly from handlers"]
- [e.g., "Do not leave TODO comments in production code — open an issue instead"]

## Review cycle

Full pattern: [docs/agentic-review-cycle.md](../docs/agentic-review-cycle.md).

- Fix whole classes of defect, not single instances; prefer allowlists and add a class-level regression test.
- After any high-severity finding, review all open findings together, group by root cause, write one fix plan, then implement once.
- Batch fixes, run targeted tests then the full suite once, and request one exact-head review per batch.
- Stop when the reviewer reports no high or medium findings (or only negligible ones); record remaining low items.
- Hygiene: never merge on a human's behalf; reply to and resolve each addressed thread with the fix commit; verify the commit has only intended files.
- Cline: reads this file each session; when handed review comments, gather all open findings first and keep auto-approve off for commit, push and merge.
