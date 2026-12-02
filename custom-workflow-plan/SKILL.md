---
name: custom-workflow-plan
user-invocable: true
description: Plan phased work for the current feature branch. Asks for a brief, researches the codebase via sub-agents, and writes the plan to the feature doc.
allowed-tools: Bash, Agent, AskUserQuestion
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

# Plan

## Parameters (from ARGUMENTS)

| Key | Purpose | Default |
|---|---|---|
| `brief:` | Skip the question and use this as the brief | — |
| `doc-path:` | Explicit path to the plan doc (skips feature doc discovery) | — |
| `research-context:` | Extra context prepended to each sub-agent research prompt | — |
| `post-write:` | Shell command to run after the plan doc is written (e.g. to update a README) | — |

## Step 1: Get the brief

Check `$ARGUMENTS` for a `brief:` key.

- If `brief:` is present: use everything after `brief:` as the brief. **Skip `AskUserQuestion` entirely.**
- If `brief:` is absent: call `AskUserQuestion` **directly and immediately** — do NOT write the question as text first. Ask:

  > "Give a brief description of what to plan."

  Provide 3 example options:
  - `"add Telegram command for snoozing reminders"` — describes a new command
  - `"refactor the prompt queue to support priorities"` — describes internal work
  - `"fix the usage log rotation bug"` — describes a bug fix

  The user will type their own answer via the **Other** field.

If the brief is empty, ask again.

## Step 2: Resolve the plan doc path

Check `$ARGUMENTS` for a `doc-path:` key.

- If `doc-path:` is present: use it directly as the plan doc path. Skip feature doc discovery entirely.
- If `doc-path:` is absent:
  1. Run `git branch --show-current` to get the current branch name.
  2. Strip the type prefix (everything up to and including the first `/`) to get the stem (e.g. `feature/2026-07-20-add-auth` → `2026-07-20-add-auth`). The feature doc is `features/<stem>.md`.

If on `main` and no `doc-path:` was given, warn the user — plan docs should be written on a feature branch. Stop.

## Step 3: Identify phases

Based on the brief alone, draft a list of phases with:
- phase number and title
- one-sentence scope summary
- key areas of the codebase likely involved (directories, modules, or file patterns — rough guesses are fine)

## Step 4: Deep research per phase

Check `$ARGUMENTS` for a `research-context:` key. If present, prepend its value to the sub-agent prompt below.

For each phase, launch a sub-agent (using the Agent tool) with the following prompt:

  "[research-context, if any]

  You are researching one phase of a planned feature to inform the planning agent.

  Phase: [phase number and title]
  Scope: [one-sentence scope summary]
  Likely areas: [directories / modules / file patterns]

  Your task:
  - Explore the relevant areas of the codebase
  - Read files needed to understand current structure, patterns, and constraints
  - Note: if you need to read large files mainly to summarise them, prefer using the haiku model for those reads
  - Return a structured research summary: what exists, what needs to change, any gotchas or dependencies

  Do NOT implement anything. Return only findings."

Collect all sub-agent findings before proceeding.

## Step 5: Draft the plan

Using the sub-agent findings, produce a detailed phased implementation plan. Every phase must have concrete steps. Tests go in the same phase as the code they target.

Store the full draft as `planDraft` — do not write it to the doc yet.

## Step 5.5: Apply writing style guide

Spawn a sub-agent with `model: haiku` and `run_in_background: false` with the following prompt:

> Read `~/.claude/skills/custom-writing-style-guide/style-guide.md`.
> Then rewrite the following plan doc to match the style guide exactly.
> Preserve all markdown structure (headings, code blocks, lists, tables) — only rewrite prose sections.
> Do not change any code, file paths, shell commands, or technical specifics.
> Return only the rewritten plan — no commentary, no explanation.
>
> {planDraft}

Store the sub-agent's returned text as `planFinal`.

## Step 6: Write the plan

Writing the plan to the doc is NOT optional — it is the final required step. Do not stop until it is done:

1. If the plan doc already exists and has frontmatter (`---` … `---`): preserve the frontmatter block and replace the content below it with `planFinal`.
2. Otherwise: write `planFinal` to the doc path resolved in Step 2.
3. Do NOT commit — leave the file uncommitted for review.

## Step 7: Post-write hook (optional)

Check `$ARGUMENTS` for a `post-write:` key. If present, run the shell command it contains. Warn the user if it fails but do not abort.
