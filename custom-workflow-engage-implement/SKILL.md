---
name: custom-workflow-engage-implement
user-invocable: true
description: Run phased implementation of an Edgar feature. Reads the plan doc from docs/thoughts/plans/ (derived from the current branch), works through each phase in a sub-agent, and verifies completion via git log between phases.
allowed-tools: Bash, Skill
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

# Edgar Engage Implement

This is a thin wrapper around `custom-workflow-implement` with Edgar-specific defaults.

## Step 1: Derive the plan doc path

1. Run `git branch --show-current` to get the current branch (e.g. `feat/2026-06-13-rate-limit-api-keys`).
2. Strip everything up to and including the first `/` to get the plan stem (e.g. `2026-06-13-rate-limit-api-keys`).
3. The plan doc path is `docs/thoughts/plans/<plan-stem>.md`.

If the branch is `main`, warn the user and stop — implementation should run on a feature branch.

If the plan doc doesn't exist, warn the user and suggest running `custom-workflow-new-engage-feature` and `custom-workflow-engage-plan` first.

## Step 2: Delegate to custom-workflow-implement

Invoke the `custom-workflow-implement` skill with these arguments:

- `doc-path: docs/thoughts/plans/<plan-stem>.md`
- `impl-context:` Edgar is a multi-tenant Fastify API (`packages/api`), React 19 admin panel (`packages/admin`), and shared types (`packages/shared`).
- `pre-commit:` `pnpm typecheck && pnpm --filter @edgar/api test:fast` (if the phase touches a `@slow`-tagged test suite, also run that file directly)
- `completion-via: git-log`
