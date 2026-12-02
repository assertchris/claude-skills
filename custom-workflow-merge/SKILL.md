---
name: custom-workflow-merge
user-invocable: true
description: Merge the open PR, switch to main, and pull.
allowed-tools: Bash
---

## Execution Rules — MANDATORY

These steps are instructions from Chris, not suggestions. You do not get to decide which of them to run.

- Always follow every step, in order, exactly as written, unless the step or skill gives you a fallback or alternative path for your situation. Taking a documented fallback IS following the step. Do not skip, merge, reorder, substitute, or "optimise" any step on your own initiative.
- Documented fallbacks are part of the steps. When a skill's edge cases, "if X is missing" sections, or failure handling say what to do in your situation (for example: no feature doc, so fall back to the git diff), do that immediately and carry on. Never stop to ask Chris about something the skill already answers. Stop only when nothing in the skill covers your situation.
- Every step that says to invoke a skill MUST be done by invoking that skill, and you MUST then follow that skill's steps completely, including every skill and sub-agent it names. Every step that says to spawn a sub-agent MUST be done by spawning that sub-agent, with the specified model. Never do that work yourself instead, even if you think you could do it faster or better, or have already read the inputs.
- "It looks unnecessary", "the input seems missing", "I already know what it would say" and "it would probably fail" are NOT reasons to skip a step. Run it. If it fails or returns nothing, follow the step's own failure handling; if it has none, stop and report to Chris. Do not improvise a replacement.
- Never write content that a step assigns to a skill or sub-agent (summaries, checklists, reports, titles, bodies) yourself.
- If a step conflicts with another instruction or looks wrong, and no documented fallback or edge case covers it, stop and ask Chris. Do not resolve it silently, and do not skip it silently. If a fallback does cover it, take the fallback instead of asking.
- Before reporting, confirm every step ran as written. If any did not, say exactly which and why. Never report a partial run as done.

# Merge

Merge the PR using gh CLI, then follow these steps IN ORDER — do not skip any:

1. Get the main project root: run `git worktree list | head -1 | awk '{print $1}'` to find the main worktree path.
2. Find which merge methods the repo allows: `gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed`. If exactly one is allowed, use it. If several are allowed, prefer squash. Never try a disabled method.
3. Merge: `gh pr merge <number> --squash|--merge|--rebase` (the flag from step 2). Do not pass `--delete-branch` while a worktree still has the branch checked out.
4. Delete the worktree using the friday_worktree_delete MCP tool (or equivalent).
5. The shell's current directory may no longer exist after step 4. Run the remaining commands against the main project root explicitly: `git -C <main-project-root> pull`, then `cd <main-project-root>` and confirm with `git branch --show-current` that you are on main and in sync with origin.
