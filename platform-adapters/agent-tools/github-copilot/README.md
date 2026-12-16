# GitHub Copilot Agent Tool Adapter

This adapter provides a repository-wide custom-instructions file for
[GitHub Copilot](https://github.com/features/copilot). Copy the template to
`.github/copilot-instructions.md` in your repository and customize it with
project context. Which Copilot clients and features use repository instructions
varies; check the current
[support matrix](https://docs.github.com/en/copilot/reference/custom-instructions-support)
before relying on a particular surface. Keep the file concise and actionable.

## Review cycle

For PR review, fix whole classes of findings, write one holistic fix plan after any high-severity finding, and batch fixes into one exact-head review (`gh pr edit <pr> --add-reviewer @copilot` or re-request in the PR UI after pushing). Read threads on that head SHA, stop when no high or medium findings remain, and never merge on the human's behalf. See [agentic-review-cycle.md](../../../docs/agentic-review-cycle.md).
