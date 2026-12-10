# Quickstart: Cursor Agent Tool Adapter

> Cursor's documented Project Rules use `.mdc` files under `.cursor/rules/`.
> This adapter uses the `alwaysApply` rule type. See the
> [official rules documentation](https://cursor.com/docs/rules) for current
> behavior and differences between Cursor interfaces.

## Target File

**Path:** `.cursor/rules/agentic-agile.mdc`

```text
your-repo/
└── .cursor/
    └── rules/
        └── agentic-agile.mdc
```

## Setup Steps

1. Copy the template into the project:

   ```bash
   mkdir -p /path/to/your-repo/.cursor/rules
   target=/path/to/your-repo/.cursor/rules/agentic-agile.mdc
   if [ -e "$target" ] || [ -L "$target" ]; then
     printf 'Refusing to overwrite %s; merge existing customizations manually first.\n' "$target" >&2
     exit 1
   fi
   cp platform-adapters/agent-tools/cursor/.cursor/rules/agentic-agile.mdc "$target"
   ```

2. Replace every `[bracketed]` or commented placeholder with project-specific
   purpose, architecture, conventions, testing, workflow, and safety details.
   Keep the `.mdc` frontmatter and its `alwaysApply: true` setting.
3. Remove sections that do not apply rather than leaving placeholders. Verify
   the rule appears and is active in the Cursor Rules panel.
4. Commit the file:

   ```bash
   git -C /path/to/your-repo add .cursor/rules/agentic-agile.mdc
   git -C /path/to/your-repo commit -m "docs: add Cursor project rule"
   ```

## Rule Format and Compatibility

The `.mdc` extension and YAML frontmatter are required for Project Rules in the
Cursor Agent interface. The root `.cursorrules` format is legacy and is not the
recommended target for new projects. Cursor interfaces may differ in which rule
formats they load; verify the current documentation for the interface in use.

Additional file-scoped rules can live beside this file:

```text
.cursor/rules/
├── agentic-agile.mdc
├── backend.mdc
└── migrations.mdc
```

Use the shared `AGENTS.md` for cross-agent onboarding and keep tool-specific
guidance in Cursor rules. Avoid maintaining conflicting copies of the same
instructions.

## Multiple Agent Tools

| Agent Tool | Target path | Notes |
|------------|-------------|-------|
| Cursor | `.cursor/rules/*.mdc` | This adapter |
| Aider | `CONVENTIONS.md` | Loaded with aider configuration |
| Claude | `CLAUDE.md` | Claude Code context |
| GitHub Copilot | `.github/copilot-instructions.md` | Copilot-specific context |
| Cline | `.clinerules/*.md` | Cline workspace rules |
| Windsurf / Devin Local | `.devin/rules/*.md` | Current Devin Local rules |
| Universal | `AGENTS.md` | Cross-agent entry point |

## Review Cycle

The template includes a short review-cycle section. Follow the
[tool-neutral pattern](../../../docs/agentic-review-cycle.md).
