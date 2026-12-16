# Quickstart: Cline Agent Tool Adapter

> Current Cline workspace rules are Markdown files under `.clinerules/` or
> `.cline/rules/`. This adapter uses `.clinerules/agentic-agile.md`; see the
> [official rules documentation](https://docs.cline.bot/customization/cline-rules)
> for current locations and behavior.

## Target File

**Path:** `.clinerules/agentic-agile.md`

```text
your-repo/
└── .clinerules/
    └── agentic-agile.md
```

## Setup Steps

1. Choose one supported target and copy the rule. The default target below
   refuses to overwrite an existing rule and stops if `.clinerules` is a legacy
   file:

   ```bash
   repo=/path/to/your-repo
   if [ -e "$repo/.clinerules" ] && [ ! -d "$repo/.clinerules" ]; then
     printf 'Existing .clinerules file; use the .cline/rules alternative or migrate it manually.\n' >&2
     exit 1
   fi
   target="$repo/.clinerules/agentic-agile.md"
   if [ -e "$target" ] || [ -L "$target" ]; then
     printf 'Target already exists; review and merge it manually before copying.\n' >&2
     exit 1
   fi
   mkdir -p "$repo/.clinerules"
   cp platform-adapters/agent-tools/cline/.clinerules/agentic-agile.md "$target"
   ```

   If `.clinerules` is a legacy file, leave it untouched while choosing the
   supported `.cline/rules/` alternative:

   ```bash
   repo=/path/to/your-repo
   target="$repo/.cline/rules/agentic-agile.md"
   if [ -e "$target" ] || [ -L "$target" ]; then
     printf 'Target already exists; review and merge it manually before copying.\n' >&2
     exit 1
   fi
   mkdir -p "$repo/.cline/rules"
   cp platform-adapters/agent-tools/cline/.clinerules/agentic-agile.md "$target"
   ```

2. Replace all `[bracketed]` or commented placeholders with your project's
   purpose, architecture, conventions, tests, workflow, and safety boundaries.
3. Keep the rule focused and remove sections that do not apply. For the
   `.cline/rules/` target, change its review-cycle link to
   `../../docs/agentic-review-cycle.md`; the default `.clinerules/` location
   uses `../docs/agentic-review-cycle.md`.
4. Open Cline's Rules panel and verify the workspace rule is detected and
   enabled. After review, stage and commit only the target you selected:

   ```bash
   # For the default .clinerules/ target:
   git -C /path/to/your-repo add .clinerules/agentic-agile.md
   git -C /path/to/your-repo commit -m "docs: add Cline workspace rule"
   ```

   ```bash
   # For the .cline/rules/ alternative:
   git -C /path/to/your-repo add .cline/rules/agentic-agile.md
   git -C /path/to/your-repo commit -m "docs: add Cline workspace rule"
   ```

## Rule Discovery and Autonomy

Cline combines Markdown rules in `.clinerules/` and `.cline/rules/`; the Rules
panel can enable or disable them. Cline also recognizes `AGENTS.md` and some
other tools' rule files, but this adapter's supported target is the Cline
workspace directory. Do not copy a rule into both directories unless you have a
specific reason to maintain both copies.

Complete the **Autonomy Guidelines** section for your project. State which
actions are allowed, which require confirmation, and which are never allowed.
In particular, define boundaries for dependency installation, CI changes,
credential access, file deletion, commits, pushes, and production operations.

## Multiple Agent Tools

| Agent Tool | Target path | Notes |
|------------|-------------|-------|
| Cline | `.clinerules/*.md` | This adapter |
| Aider | `CONVENTIONS.md` | Loaded with aider configuration |
| Cursor | `.cursor/rules/*.mdc` | Cursor Project Rules |
| Windsurf / Devin Local | `.devin/rules/*.md` | Current Devin Local rules |
| Claude | `CLAUDE.md` | Claude Code context |
| GitHub Copilot | `.github/copilot-instructions.md` | Copilot-specific context |
| Universal | `AGENTS.md` | Cross-agent entry point |

## Review Cycle

The template includes a short review-cycle section. Follow the
[tool-neutral pattern](../../../docs/agentic-review-cycle.md).
