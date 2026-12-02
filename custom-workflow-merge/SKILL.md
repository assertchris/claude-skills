---
name: custom-workflow-merge
user-invocable: true
description: Merge the open PR, switch to main, and pull.
allowed-tools: Bash
---

## Execution Rules — MANDATORY

These steps are instructions from Chris, not suggestions. You do not get to decide which of them to run.

- Run every step, in order, exactly as written. Do not skip, merge, reorder, substitute, or "optimise" any step.
- Every step that says to invoke a skill MUST be done by invoking that skill, and you MUST then follow that skill's steps completely, including every skill and sub-agent it names. Every step that says to spawn a sub-agent MUST be done by spawning that sub-agent, with the specified model. Never do that work yourself instead, even if you think you could do it faster or better, or have already read the inputs.
- "It looks unnecessary", "the input seems missing", "I already know what it would say" and "it would probably fail" are NOT reasons to skip a step. Run it. If it fails or returns nothing, follow the step's own failure handling; if it has none, stop and report to Chris. Do not improvise a replacement.
- Never write content that a step assigns to a skill or sub-agent (summaries, checklists, reports, titles, bodies) yourself.
- If a step conflicts with another instruction or looks wrong, stop and ask Chris. Do not resolve it silently, and do not skip it silently.
- Before reporting, confirm every step ran as written. If any did not, say exactly which and why. Never report a partial run as done.

# Merge

Merge the PR using gh CLI, then follow these steps IN ORDER — do not skip any:

1. Get the main project root: run `git worktree list | head -1 | awk '{print $1}'` to find the main worktree path.
2. Merge and delete the worktree using the friday_worktree_delete MCP tool (or equivalent).
3. Run `cd <main-project-root>` in bash to move the shell to the main project directory.
4. Pull main: `git pull`.
