# Claude Agent Tool Adapter

This adapter provides a project instruction file for
[Claude Code](https://code.claude.com/docs/en/memory). Copy the `CLAUDE.md`
template from this directory to your repository root and customize its
placeholders. Claude Code automatically loads applicable `CLAUDE.md` files
from the working directory hierarchy; consult the current documentation for
nested files, imports and memory behavior.

## Review cycle

For PR review, fix whole classes of findings, write one holistic fix plan after any high-severity finding, and batch fixes into one review triggered once on the pushed head. Stop when no high or medium findings remain, and never merge on the human's behalf. See [agentic-review-cycle.md](../../../docs/agentic-review-cycle.md).
