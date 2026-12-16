# Windsurf / Devin Local Agent Tool Adapter

This adapter provides an always-on workspace rule for Windsurf's current
Devin Local experience at `.devin/rules/agentic-agile.md`. Its `trigger:
always_on` frontmatter enables the rule for all interactions. See the
[official Devin Local rules documentation](https://docs.devin.ai/work-with-devin/develop-with-devin/rules)
for current paths and behavior.

Legacy Windsurf rule files may be imported by Devin Local, but this adapter
uses the current `.devin/rules/` location for new projects.

**Review cycle:** the target file includes a short review-cycle section; the
full pattern is in [docs/agentic-review-cycle.md](../../../docs/agentic-review-cycle.md).
