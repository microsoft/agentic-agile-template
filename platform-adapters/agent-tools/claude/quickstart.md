# Quickstart: Claude Agent Tool Adapter

## Target File

**Path:** `CLAUDE.md` at your repository root

```
your-repo/
└── CLAUDE.md    ← place the template here
```

---

## Setup Steps

### 1. Copy the template

Copy `CLAUDE.md` from this directory to your repository root:

```bash
cp platform-adapters/agent-tools/claude/CLAUDE.md /path/to/your-repo/CLAUDE.md
```

### 2. Replace placeholder content

Open `CLAUDE.md` and replace every section marked with `[brackets]` or `<!-- comments -->`:

- `[Your Project Name]` → your actual project name
- `[Describe your project here]` → 2–3 sentences about purpose, audience, and constraints
- `[e.g., TypeScript, Python, Go]` → your primary language
- Framework, dependencies, structure, conventions, test setup, build commands

### 3. Delete sections you don't need

Not every project requires every section. Remove sections that don't apply rather than leaving placeholders. An accurate short file is more useful than an inaccurate long one.

### 4. Commit the file

```bash
git add CLAUDE.md
git commit -m "docs: add agent context file"
```

---

## Discovery

Claude Code loads applicable `CLAUDE.md` files from the current working
directory and its parent directories. The project-root file is the target for
this adapter; nested files may be loaded when working in their subdirectories.
See the current [memory and project instructions documentation](https://code.claude.com/docs/en/memory)
for hierarchy, imports and behavior.

---

## Configuration Notes

- **Use the target name `CLAUDE.md`** for this adapter. Other tools may use different instruction files; do not assume Claude Code loads them unless the current documentation or project configuration says so.

- **Keep the file under ~500 lines** — Longer files consume more context window on every interaction. Prioritize actionable information over completeness. If your conventions are extensive, link to external documents rather than inlining them.

- **Keep it current** — An outdated `CLAUDE.md` is worse than none. Agents will follow stale instructions confidently. Update the file whenever your process, conventions, or structure changes (see the Documentation Maintenance section in the template).

- **No secrets** — Do not include credentials, API keys, or environment-specific configuration. `CLAUDE.md` is a documentation file committed to version control.

---

## Multiple Agent Tools Compatibility

If your team uses more than one AI coding assistant, you can maintain parallel adapter files:

| Agent Tool | File Path | Notes |
|------------|-----------|-------|
| Claude | `CLAUDE.md` | Auto-loaded at repo root |
| GitHub Copilot | `.github/copilot-instructions.md` | Copilot-specific, typically shorter |
| Cursor | `.cursor/rules/*.mdc` | Cursor Project Rules; see [`platform-adapters/agent-tools/cursor/`](../cursor/) |
| Cline | `.clinerules/*.md` | Cline workspace rules; see [`platform-adapters/agent-tools/cline/`](../cline/) |
| Windsurf / Devin Local | `.devin/rules/*.md` | Current Devin Local rules; see [`platform-adapters/agent-tools/windsurf/`](../windsurf/) |
| _Universal_ | `AGENTS.md` | Cross-agent canonical entry point (`agents.md` convention) |

**Recommended approach:** Maintain a comprehensive `CLAUDE.md` as the source of truth, then create shorter adapter files for other tools that reference or summarize it. Avoid duplicating content — keep one authoritative source and derive the others.

```
your-repo/
├── CLAUDE.md                          # Full context (this adapter)
├── AGENTS.md                          # Universal cross-agent entry point (can reference CLAUDE.md)
└── .github/
    └── copilot-instructions.md        # Copilot adapter (abbreviated subset)
```

## Review Cycle

The template file includes a `Review Cycle` section; keep it when you copy. In short:

1. Fix whole classes of findings, not instances; after any high-severity finding write one holistic fix plan first.
2. Push one validated batch, then request one exact-head review from the
   repository's configured reviewer. Use a Claude Code review command only when
   the installed client and repository configuration support it.
3. Stop when no high or medium findings remain.
4. Hygiene: never merge on the human's behalf; reply to and resolve threads with the fix commit; check the commit has only intended files.

Full pattern: [agentic-review-cycle.md](../../../docs/agentic-review-cycle.md).
