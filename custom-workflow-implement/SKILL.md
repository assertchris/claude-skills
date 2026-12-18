---
name: custom-workflow-implement
user-invocable: true
description: Run phased implementation from the current branch's feature doc. Works through each phase in a sub-agent, verifying completion between phases.
allowed-tools: Bash, Agent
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

# Implement

## Parameters (from ARGUMENTS)

| Key | Purpose | Default |
|---|---|---|
| `doc-path:` | Explicit path to the plan doc (skips feature doc discovery) | — |
| `impl-context:` | Extra context prepended to each sub-agent implementation prompt | — |
| `pre-commit:` | Shell commands to run before committing (newline or semicolon separated) | `npm run check` |
| `completion-via:` | How to check phase completion: `progress` (Progress section in doc) or `git-log` (commit message starts with `Phase N:`) | `progress` |

## Step 1: Resolve the plan doc path

Check `$ARGUMENTS` for a `doc-path:` key.

- If `doc-path:` is present: use it directly. Skip feature doc discovery.
- If `doc-path:` is absent:
  1. Run `git branch --show-current` to get the branch name.
  2. Strip the type prefix (everything up to and including the first `/`) to get the stem (e.g. `feature/2026-07-20-add-auth` → `2026-07-20-add-auth`). The feature doc is `features/<stem>.md`.

If on `main` and no `doc-path:` was given, warn the user and stop — implementation should run on a feature branch.

## Step 2: Resolve parameters

- **`impl-context:`** — extract from ARGUMENTS, or use empty string.
- **`pre-commit:`** — extract from ARGUMENTS, or default to `npm run check`.
- **`completion-via:`** — extract from ARGUMENTS, or default to `progress`.

## Step 3: Find incomplete phases

Read the plan doc. It contains phases as headings (e.g. `### Phase 1 — Title` or `### Phase 1: Title`).

Determine which phases are already complete based on `completion-via:`:

- **`progress`**: The Progress section at the bottom of the doc tracks Completed / In Progress / To Do. Any phase listed under "Completed" is done — skip it.
- **`git-log`**: Run `git log --oneline`. Any commit whose message starts with `Phase N:` means that phase is complete — skip it.

## Step 3b: Collect the repo's rule files

Once per run, from the repo root, list every rule file that exists:

```bash
ls CLAUDE.md AGENTS.md CONTRIBUTING.md .claude/rules/*.md 2>/dev/null
```

Store the result as `RULE_FILES`. Rule files under `.claude/rules/` may start with a `paths:` header that scopes them to certain files; they still go in the list.

If the list is empty, set `RULE_FILES` to "none" and carry on.

## Step 4: Implement each incomplete phase

For each incomplete phase, in order:

1. Launch a sub-agent (using the Agent tool) with the following prompt:

   "[impl-context, if any]

   You are implementing a single phase of a feature. Here is what to do:

   Phase: [phase number and title from the plan doc]

   Instructions:
   - Before writing any code, read every one of these rule files in full: [RULE_FILES]. They hold the repo's pre-commit checks, code style rules, and testing conventions. A rule file with a `paths:` header applies to the files it matches, including files you are about to create.
   - Read the plan doc at [path] for full context on this phase
   - Implement ONLY this phase
   - Run the following pre-commit checks and fix any issues: [pre-commit commands]
   - Before you commit, review your full diff (`git diff` plus any new files) against each rule file that applies to the paths you changed. The pre-commit checks do not cover most rules, so read the rules again and compare. Fix every breach and re-run the pre-commit checks. Do not commit until the diff follows the rules.
   - When running tests, scope them to this branch only — do NOT run the full test suite. Run `git diff main...HEAD --name-only` to identify changed source files, derive the corresponding test files, and pass only those to the test runner. CI handles full-suite regressions; local runs must be fast.
   - [If completion-via is 'progress':] Update the plan doc's Progress section: move this phase from To Do/In Progress to Completed
   - Commit all changes with a message starting with 'Phase N: ' (e.g. 'Phase 1: Add Question types and extend PlanState')

   Do NOT work on any other phase. Stop after committing. In your final message, add a line `Rules checked:` naming each rule file you compared the diff against, and how many breaches you fixed (or none)."

2. After the sub-agent finishes, verify completion based on `completion-via:`:
   - **`progress`**: Re-read the plan doc's Progress section. Confirm this phase now appears under "Completed".
   - **`git-log`**: Run `git log --oneline -5`. Confirm the most recent commit starts with `Phase N:` for this phase.
   - Also confirm the sub-agent's final message has a `Rules checked:` line that names the rule files from `RULE_FILES` (unless `RULE_FILES` is "none"). If it is missing or names none of them, treat the phase as failed.
   - If verification fails, tell the user which phase failed and stop — do not continue.

3. Move to the next incomplete phase.

When all phases are done, tell the user: "All phases complete."

If every phase is already complete, report "All phases already complete."
