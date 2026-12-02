---
name: custom-workflow-pr
user-invocable: true
description: Open a PR assigned to assertchris, then watch CI until it passes or fails. Only use when Chris explicitly asks to open or create a PR — never invoke just because commits need pushing.
allowed-tools: Bash, Skill
---

# PR

## Execution Rules — MANDATORY

These steps are instructions from Chris, not suggestions. You do not get to decide which of them to run.

- Always follow every step, in order, exactly as written, unless the step or skill gives you a fallback or alternative path for your situation. Taking a documented fallback IS following the step. Do not skip, merge, reorder, substitute, or "optimise" any step on your own initiative.
- Documented fallbacks are part of the steps. When a skill's edge cases, "if X is missing" sections, or failure handling say what to do in your situation (for example: no feature doc, so fall back to the git diff), do that immediately and carry on. Never stop to ask Chris about something the skill already answers. Stop only when nothing in the skill covers your situation.
- Every step that says to invoke a skill MUST be done by invoking that skill, and you MUST then follow that skill's steps completely, including every skill and sub-agent it names. Never do that work yourself instead.
- "It looks unnecessary", "the input seems missing" and "I already know what it would say" are NOT reasons to skip a step. Run it. If it fails, follow its own failure handling, or stop and report to Chris. Do not improvise a replacement.
- If a step conflicts with another instruction or looks wrong, and no documented fallback or edge case covers it, stop and ask Chris. Do not resolve it silently, and do not skip it silently. If a fallback does cover it, take the fallback instead of asking.
- Before reporting, confirm every step ran as written. If any did not, say exactly which and why. Never report a partial run as done.

## Parameters (from ARGUMENTS)

| Key | Purpose | Default |
|---|---|---|
| `doc-path:` | Explicit path to the plan/feature doc — passed through to `custom-pr-summary` | — |
| `draft` | Create the PR as a draft | false |
| `base:` | Override the PR base branch (passed through to `custom-submit-pr`) | repo default |
| `body:` | Pre-composed PR body — skips summary generation and style guide in `custom-submit-pr` | — |

Use the /custom-submit-pr skill to push and open a PR. Pass through `doc-path:`, `draft`, `base:`, and `body:` from ARGUMENTS unchanged.

Once the PR URL is returned, invoke the `custom-watch-ci` skill, passing `pr-url: <pr-url>`. This skill polls CI, skips label-related failures, attempts to fix real failures, and loops until green or max attempts reached.

When `custom-watch-ci` exits (green or stopped), store the QA checklist in topic meta:

1. Extract the topic ID from the current session scope — the numeric portion of `user::chris::<N>`. If the scope is not in this format (e.g. general session), skip meta storage and proceed to reporting.
2. Run the `custom-qa-checklist` skill unconditionally to generate the checklist markdown.
3. Run `git rev-parse HEAD` to capture the current commit SHA.
4. Capture the absolute path of the repository (`git rev-parse --show-toplevel`).
5. Call `friday_topic_set_meta` three times:
   - `{ id: <topic_id>, key: "qa_checklist", value: "<checklist text, or empty string if generation failed or returned nothing>" }`
   - `{ id: <topic_id>, key: "qa_checklist_commit", value: "<SHA>" }`
   - `{ id: <topic_id>, key: "qa_checklist_repo", value: "<absolute repo path>" }`

If checklist generation fails for any reason, store an empty string for `qa_checklist` (do not skip the step). Note the failure in the final response.

After meta storage (or if skipped), report the PR URL and that it is ready to merge.
