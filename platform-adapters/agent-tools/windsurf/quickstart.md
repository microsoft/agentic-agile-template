# Quickstart: Windsurf / Devin Local Agent Tool Adapter

> Current Windsurf documentation directs users to Devin Local. Its workspace
> rules use `.devin/rules/*.md` with frontmatter such as `trigger: always_on`.
> See the [official rules documentation](https://docs.devin.ai/work-with-devin/develop-with-devin/rules)
> for current discovery behavior.

## Target File

**Path:** `.devin/rules/agentic-agile.md`

```text
your-repo/
└── .devin/
    └── rules/
        └── agentic-agile.md
```

## Setup Steps

1. Copy the rule into the project:

   ```bash
   mkdir -p /path/to/your-repo/.devin/rules
   target=/path/to/your-repo/.devin/rules/agentic-agile.md
   if [ -e "$target" ] || [ -L "$target" ]; then
     printf 'Refusing to overwrite %s; merge existing customizations manually first.\n' "$target" >&2
     exit 1
   fi
   cp platform-adapters/agent-tools/windsurf/.devin/rules/agentic-agile.md "$target"
   ```

2. Replace all `[bracketed]` or commented placeholders with your project's
   purpose, architecture, conventions, tests, workflow, and safety boundaries.
   Preserve the YAML frontmatter and `trigger: always_on` value.
3. Remove sections that do not apply. If the project already uses another
   supported trigger, follow the current Devin Local documentation and choose
   the trigger intentionally.
4. Open Devin Local and verify the workspace rule is detected. Commit the file
   after review:

   ```bash
   git -C /path/to/your-repo add .devin/rules/agentic-agile.md
   git -C /path/to/your-repo commit -m "docs: add Devin Local workspace rule"
   ```

## Legacy Windsurf Files

Devin Local can import legacy Windsurf rules, but this adapter's target for new
projects is `.devin/rules/`. Do not add a legacy `.windsurfrules` file or
`.windsurf/rules/` directory unless you need to support an existing installation
and have verified that behavior against the official documentation.

## Multiple Agent Tools

| Agent Tool | Target path | Notes |
|------------|-------------|-------|
| Windsurf / Devin Local | `.devin/rules/*.md` | This adapter |
| Aider | `CONVENTIONS.md` | Loaded with aider configuration |
| Cursor | `.cursor/rules/*.mdc` | Cursor Project Rules |
| Cline | `.clinerules/*.md` | Cline workspace rules |
| Claude | `CLAUDE.md` | Claude Code context |
| GitHub Copilot | `.github/copilot-instructions.md` | Copilot-specific context |
| Universal | `AGENTS.md` | Cross-agent entry point |

## Review Cycle

The template includes a short review-cycle section. Follow the
[tool-neutral pattern](../../../docs/agentic-review-cycle.md).
