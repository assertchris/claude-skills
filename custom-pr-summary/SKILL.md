---
name: custom-pr-summary
description: Generates a concise GitHub pull request summary from the feature doc for the current branch. Use when user asks to create a PR summary, PR description, or wants to extract key information from a feature doc for a pull request.
allowed-tools: Read, Glob, Bash(git *)
user-invocable: true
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

# PR Summary Generator

This skill generates a concise, punchy GitHub pull request summary from feature documentation, extracting only the most important information for code reviewers.

## Purpose

Feature docs are comprehensive and perfect for resuming work across sessions, but they create walls of text when copied into PRs. This skill extracts:
1. A brief summary of what changed and why
2. Files changed, grouped by type of change
3. Specific files reviewers should focus on

## Parameters (from ARGUMENTS)

| Key | Purpose | Default |
|---|---|---|
| `doc-path:` | Explicit path to the plan/feature doc (skips discovery) | — |

## Process

### Step 1: Resolve Doc Path

Check `$ARGUMENTS` for a `doc-path:` key.

- If `doc-path:` is present: use it directly. **Skip Steps 2–3 entirely.**
- If `doc-path:` is absent: continue to Steps 2–3.

### Step 2: Detect Current Branch

```bash
git branch --show-current
```

Extract the branch name and handle common patterns:
- `feature/sports-2345-add-something` → `sports-2345-add-something`
- `sports-2345-add-something` → `sports-2345-add-something`
- `bugfix/fix-thing` → `fix-thing`

### Step 3: Find Feature Doc

```bash
ls features/ | grep "<branch-name-without-prefix>"
```

If no feature doc exists, do NOT stop or ask. Fall back to the branch itself:
- Build the summary from `git log --oneline main...HEAD` (use the PR base branch if known) and `git diff --stat main...HEAD`
- Skip Steps 4 and 5; go straight to Step 6 using what the commits and diff show: what changed and why (from commit messages), files grouped by directory or type (from `git diff --name-only main...HEAD`), and key review areas (the largest or most critical files)
- Note in the output that no feature doc was used and the summary came from the branch diff

### Step 4: Read Doc

Read the doc at the resolved path.

**Detecting doc format** — inspect the file to determine which format it uses:

- **Feature doc format**: has sections like `## Overview`, `## Requirements`, `## Files Modified/Created`, `## Progress`. Extract as described below.
- **Plan doc format** (Edgar): has YAML frontmatter (`---` … `---`), an `## Overview` section, and phases as `### Phase N: Title` headings each with `**Files:**` and `**Tests:**` lines. Extract differently — see Step 5b.

### Step 5a: Extract Key Information (feature doc format)

Parse the feature doc and extract:

**For Summary Section:**
- Overview section (1-3 paragraphs)
- Target Outcome (what this feature enables)
- Problem statement (from Background / Current Behavior)
- Key requirements (from Requirements section)

**For Files Changed:**
- Use the "Files Modified/Created" section
- Keep the groupings (Database, Models, Services, Controllers, Views, Tests, etc.)
- Remove placeholder entries (anything with `{{}}`)
- Preserve the format: `path` — description

**For Key Review Areas:**
Identify files that reviewers should focus on by looking for:
- Core logic changes (Services / Core section)
- New models or significant model changes
- API endpoints or controller changes
- Database migrations
- Complex business logic

Typically prioritize in this order:
1. Database migrations (schema changes need careful review)
2. Core services/business logic (where the main changes are)
3. API endpoints/controllers (contract changes)
4. Models (data structure changes)

### Step 5b: Extract Key Information (plan doc format)

Parse the plan doc and extract:

**For Summary Section:**
- `topic:` from frontmatter — the one-line feature description
- `## Overview` section content (may be brief or TODO — use git log to supplement if sparse: `git log --oneline main...HEAD`)
- Phase titles — listed as a high-level "what was built" summary

**For Files Changed:**
- Collect all `**Files:**` lines across all phases
- Group by package/directory (e.g. `packages/api`, `packages/admin`, `packages/shared`)

**For Key Review Areas:**
- Identify phases with the most files or most complex scope
- Prioritise migration files, service layer, and route/controller changes

### Step 6: Generate PR Summary

Create a concise summary with this structure:

```markdown
## Summary

[2-5 bullet points OR 1-2 short paragraphs describing:
- What problem this solves
- What changed at a high level
- Key user/system capability changes]

## Files Changed

### [Category 1]
- `path` — description

### [Category 2]
- `path` — description

[... other categories with actual changes ...]

## Key Review Areas

Focus your review on:
- **`path/to/key/file.php`** — [why this is important to review]
- **`path/to/another/file.php`** — [why this is important to review]
- **`path/to/migration.php`** — [why this is important to review]
```

### Step 7: Format and Present

- **CRITICAL: Display raw markdown with all formatting characters visible** — The user needs to copy/paste the summary WITH markdown syntax (##, -, **, `, etc.) directly into GitHub. DO NOT just render the markdown visually - show the actual markdown characters so they can be copied.
- **Output in markdown format** — The entire PR summary should be formatted as markdown
- Use bullet points for summary if there are 3+ distinct changes
- Use paragraphs if it's a cohesive single feature
- Keep descriptions concise (under 200 words for summary)
- Only include file categories that have actual changes (no placeholders)
- Limit "Key Review Areas" to 3-5 most important files
- Use proper markdown syntax: headers (##), lists (-), bold (**), code blocks (`)

## Example Usage

**User**: "Generate a PR summary" or "/pr-summary"

**Process**:
1. Run `git branch --show-current` → `feature/sports-2456-improve-caching`
2. Find feature doc → `features/sports-2456-improve-caching.md`
3. Read and parse the feature doc
4. Extract: overview, target outcome, files changed, identify core changes
5. Generate concise PR summary
6. Present the formatted summary to the user with all markdown characters visible (##, -, **, `, etc.)

## Edge Cases

### No Feature Doc Found
If the feature doc doesn't exist, use the branch-diff fallback described in Step 3. Do not stop or ask.

### Feature Doc Has Only Placeholders
If the feature doc hasn't been filled in (still has `{{PLACEHOLDERS}}`):
- Use whatever sections are filled in, and fill the gaps from `git log` and `git diff` as in Step 3
- Never copy placeholder text into the output, and do not stop to ask

### Main/Master Branch
If on main or master branch:
- Inform the user this doesn't make sense for main branch
- Ask if they meant to run this on a feature branch

### No Files Changed Section
If the "Files Modified/Created" section is empty or only placeholders:
- Fall back to using `git diff --name-only main...HEAD` to list changed files
- Group them by directory/type manually
- Note in output that this was generated from git diff

### Multiple Possible Feature Docs
If multiple feature docs match the branch name:
- Pick the closest name match to the branch; if still tied, pick the most recently modified
- Say in the output which doc was used. Do not stop to ask

## Don'ts

1. **DON'T** copy the entire feature doc into the PR summary
2. **DON'T** include placeholder entries (those with `{{}}`) in the output
3. **DON'T** include "Session History" or "Progress" sections from feature doc
4. **DON'T** include "Questions/Decisions Needed" unless critical for reviewers
5. **DON'T** include testing details unless specifically relevant to review
6. **DON'T** make the summary longer than 400 words
7. **DON'T** list every single file if there are 20+ files—group them or summarize

## Success Criteria

A successful PR summary:
- **Displays raw markdown syntax characters** — Shows ##, -, **, `, etc. so the user can copy/paste directly into GitHub
- Is formatted in markdown (with proper headers, lists, bold text, code blocks)
- Is concise (under 400 words)
- Clearly explains WHAT changed and WHY
- Lists files grouped logically
- Highlights 3-5 key files for review focus
- Contains no placeholder text
- Is ready to copy-paste into a GitHub PR description with all formatting intact
- Makes reviewers excited (or at least informed) about the changes
