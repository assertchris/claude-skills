---
name: custom-workflow-review
description: Comprehensive PR review that loops code review and blast radius analysis, repairing issues between each pass until both phases come back clean.
user-invocable: true
allowed-tools: Bash(*), Read, Edit, Write, Glob, WebFetch, mcp__friday__friday_pr_review_avoid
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

# Custom Review

Run a two-phase, self-healing review loop on a pull request. The review operates in one of two modes depending on whose PR is being reviewed.

---

## Step 1: Determine Mode

### Get the PR reference

Parse the user's input for a PR number or GitHub PR link.

- PR number → use directly.
- PR link → extract the number.
- Nothing provided → stop and ask: "Which PR should I review? Provide a PR number or GitHub link."

Confirm the PR is open (not merged, not draft, not closed). If not open, stop and tell the user.

Fetch PR metadata:

```bash
gh pr view <number> --json number,title,headRefName,baseRefName,author,url
```

### Determine the mode

**Mode A — Own PR**: The PR's author is Chris's GitHub username (`assertchris`) or the Friday bot account (`fridaytherobot`, which opens PRs on Chris's behalf), AND the PR's `headRefName` is checked out in a local worktree (the current one, or one listed by `git worktree list`). In this case, fixes go directly onto the PR branch — no separate review branch is needed. Use that worktree as the working directory.

**Mode B — Someone else's PR (automated review)**: The PR belongs to any other author, OR its head branch is not checked out in any local worktree. In this case, a new review branch must be created.

---

## Step 2 (Mode B only): Set Up Review Worktree and Branch

Skip this step entirely for Mode A.

### Check out the PR branch into a new worktree

```bash
# Fetch the PR branch
git fetch origin <headRefName>

# Create a worktree for the PR branch (do not disturb the current worktree)
git worktree add /tmp/review-<pr-number> origin/<headRefName>
```

All subsequent git operations in Mode B run inside `/tmp/review-<pr-number>`.

### Create a review branch off the PR branch

```bash
cd /tmp/review-<pr-number>
git checkout -b review/<pr-number>-<slug>
# <slug> is the PR title lowercased, spaces replaced with hyphens, max 40 chars
# DO NOT push this branch to remote — it is local-only
```

Record:
- **Review worktree**: `/tmp/review-<pr-number>`
- **Review branch**: `review/<pr-number>-<slug>`
- **Target branch** (what the review PR will merge into): `<headRefName>` (the original PR's branch — NOT main)

All commits during the review go to the review branch. Never commit directly to `<headRefName>`.

---

## Step 3: Phase 1 — Code Review Loop

Run the following loop up to **5 times**. Stop early if the review comes back clean.

### Working directory

- Mode A: current worktree root.
- Mode B: `/tmp/review-<pr-number>`.

### Each iteration

**Review (main agent)**

Invoke the `/code-review` skill directly on PR #N. Do not spawn a sub-agent for this — run it inline. Collect every issue it surfaces with confidence ≥ 80.

- If no significant issues: Phase 1 is done. Move to Phase 2.
- If issues found: spawn the repairer.

**Sub-agent — Code Repairer**

Spawn a sub-agent. Give it the full issue list, the absolute working directory path, and this instruction:

> You are a code repairer. Your job is to fix code issues and commit the result. You MUST commit before returning — do not summarise, do not report, do not stop at "here's what I'd change." Actually change the files, then commit. Do NOT push — the review branch is local-only.
>
> Working directory: [absolute path — Mode A: project root, Mode B: /tmp/review-<pr-number>]
>
> For each issue in the list:
> 1. Read the file at the given path.
> 2. Apply the minimal correct fix. Do not touch anything unrelated.
> 3. Write the fix back.
>
> Once all files are fixed:
> 4. `git add` each changed file by name (do NOT use `git add .`).
> 5. `git commit -m "fix(review): [brief description] (code-review round N)"`
> 6. For Mode A only: `git push`
>
> Return the commit SHA and a one-line summary of what was fixed. If you cannot fix an issue, say why — but still commit everything else.

Wait for the repairer to complete. Then start the next iteration.

If 5 rounds complete without a clean pass, stop and report the outstanding issues to the user.

---

## Step 4: Phase 2 — Blast Radius Loop

Run the following loop up to **5 times**. Stop early if the analysis comes back clean.

**Never save the blast radius report or any of its findings to a file.** Use the results in-memory only. Do not write a blast report to disk, to notes, or anywhere else.

### Each iteration

**Analysis (main agent)**

Read and follow `BLAST-RADIUS.md` in this skill's directory (`~/.claude/skills/custom-workflow-review/BLAST-RADIUS.md`) to perform the full blast radius analysis inline. The PR diff and working directory are already available from Phase 1 — do not re-fetch or re-checkout.

Collect every RED or AMBER finding, every CRITICAL or HIGH security issue, and every Low or Medium effort test gap.

- If nothing significant: Phase 2 is done. Move to Step 5.
- If findings: spawn the repairer.

**Sub-agent — Blast Radius Repairer**

Spawn a sub-agent. Give it the full findings list and the working directory, and this instruction:

> You are a code repairer. Your job is to fix code issues and commit the result. You MUST commit before returning. Do NOT push — the review branch is local-only.
>
> Working directory: [absolute path — Mode A: project root, Mode B: /tmp/review-<pr-number>]
>
> Fix every actionable finding in the list:
> - CRITICAL/HIGH security findings: apply the minimal code fix.
> - Low/Medium effort test gaps: write the missing test.
> - RED/AMBER deployment risks that can be addressed in code: apply the fix.
> - Tenant divergences and High-effort test gaps: do NOT fix — note them for the final report instead.
>
> Once all files are fixed:
> 1. `git add` each changed file by name (do NOT use `git add .`).
> 2. `git commit -m "fix(review): [brief description] (blast-radius round N)"`
> 3. For Mode A only: `git push` — this is MANDATORY for Mode A. Do not return without confirming it succeeded.

Wait for the repairer to complete. Then start the next iteration.

If 5 rounds complete without a clean pass, stop and report the outstanding findings to the user.

---

## Step 5: Final Report

### Bullet item format (used everywhere in this skill)

Every bullet that describes a fix — in the final report, the fix PR body, the automated review comment, and the diff comment — must follow this exact format:

```
- **[area or file]:** [what the problem was] → [what was changed to fix it]
```

- The **area or file** is a short label: a filename, a function name, or a category (e.g. `docedit.py:85`, `locate_text()`, `Security`).
- The **problem** is a plain-English sentence describing what was wrong or at risk (not what was done).
- The **fix** is a plain-English sentence describing the concrete change made.

Example:
```
- **locate_text() (docedit.py:120):** Empty needle caused an infinite loop with no escape condition → added an early `ValueError` guard at the top of the function
- **insert_table_after() null guard:** `style_table_reqs(None, …)` could crash with `TypeError` after a post-fill re-fetch returned nothing → added a null check on `new_t` before calling it
```

Never describe only the fix. Never describe only the problem. Both parts are required.

### Conciseness rule — no exceptions

**Get to the point. You are not paid by the word. The more you write, the less people read.**

When pointing out a problem:
- State what is wrong in one sentence.
- State the recommended fix in one sentence.
- Stop. Do not pad, hedge, contextualise, or explain the broader implications unless they are non-obvious and genuinely load-bearing.

Bad: "This is an interesting pattern but I noticed that in certain edge cases, particularly when the input is null, there could potentially be a TypeError thrown which might cause issues downstream in the application..."

Good: "Null input causes a TypeError here. Add a null guard before the call."

Every issue report must fit the shape: **[Problem]. [Fix].**

---

### Style the report text

Before posting anything, run the report body through the writing style guide via a sub-agent so the main session isn't blocked.

Spawn a sub-agent with model `haiku` and the following prompt:

> Read `~/.claude/skills/custom-writing-style-guide/style-guide.md`. Then rewrite the following markdown to match the style guide exactly. Return only the rewritten text — no commentary, no explanation.
>
> {report markdown}

Use the sub-agent's returned text as the report body for all subsequent comment and PR body steps.

### Post the report comment

Post the styled report as a comment on the PR being reviewed:

```bash
gh pr comment <number> --body "<styled report>"
```

Report format:

```markdown
# Review Complete: [PR title] (#[number])

**Code review rounds**: N | **Blast radius rounds**: N | **Overall**: GREEN/AMBER/RED — [one-line verdict]

<details>
<summary>QA Readiness</summary>

| Area | Status | Summary |
|------|--------|---------|
| Security | GREEN/AMBER/RED | [one line] |
| Test coverage | GREEN/AMBER/RED | [one line] |
| Tenant safety | GREEN/AMBER/RED | [one line] |
| Deployment risk | GREEN/AMBER/RED | [one line] |

</details>

<details>
<summary>Still requires human attention (N items)</summary>

[Bullet list of tenant divergences, high-effort test gaps, or anything that could not be automatically repaired. If none, write a single item: "Nothing — all issues were resolved automatically."]

</details>

<details>
<summary>What was fixed (N issues across N rounds)</summary>

[Bullet list using the "Bullet item format" defined above — every item must include both the problem and the fix. Group by phase and round.]

</details>
```

**Collapsible rule — no exceptions**: Every table, every list, and every code or diff block in the report must be inside a `<details>`/`<summary>` block. The only content that appears outside a `<details>` block is the heading, the round/overall status line, and any single-sentence prose. Summary lines must be descriptive and include counts where applicable (e.g. "What was fixed (12 issues across 3 rounds)", "Still requires human attention (3 items)") — never just "Details".

Present the report to the user and call out anything still requiring human attention.

---

## Step 6 (Mode B only): Post Review Fixes as Diff Comment

Skip this step entirely for Mode A.

**Never open a fix branch or fix PR for someone else's PR.** Always post fixes as a diff comment on the original PR, regardless of whether the branch exists in upstream.

Generate the diff of everything on the review branch relative to the PR's head:

```bash
git -C /tmp/review-<pr-number> diff origin/<headRefName>...review/<pr-number>-<slug>
```

Style the prose sections of the comment body through the writing style guide before posting — the diff block itself is structural and must not be touched.

Spawn a sub-agent with model `haiku` and the following prompt:

> Read `~/.claude/skills/custom-writing-style-guide/style-guide.md`. Then rewrite the following prose to match the style guide exactly. Return only the rewritten text — no commentary, no explanation.
>
> {prose portion without the diff}

Use the sub-agent's returned text to compose the final body, wrapping the raw diff block.

Post it as a comment on the original PR:

```bash
gh pr comment <number> --body "$(cat <<'EOF'
## Review fixes (diff)

<styled intro prose>

<details>
<summary>Suggested diff (click to expand)</summary>

\`\`\`diff
[diff output]
\`\`\`

</details>

<details>
<summary>What these fix (N issues)</summary>

[Bullet list using the "Bullet item format" from Step 5 — every item must state the problem AND the fix. Copy from the Step 5 "What was fixed" list.]

</details>
EOF
)"
```

Inform Chris that the diff has been posted as a comment.

### Clean up the worktree

After the diff comment is posted — remove the temporary worktree:

```bash
git worktree remove /tmp/review-<pr-number> --force
```

---

## Notes

- Phases run sequentially. Complete Phase 1 before starting Phase 2.
- Sub-agents run the skills whole — do not break the skills into micro-tasks.
- **Mode A repairer sub-agents MUST run `git push` as their final act.** A Mode A repair that is not pushed never happened. Do not return from a Mode A repairer sub-agent without confirming `git push` exited 0.
- **Mode B repairer sub-agents MUST NOT push.** The review branch is local-only. Never push a `review/*` branch to remote under any circumstances.
- If a fix is ambiguous or risky, the repairer sub-agent must surface it to the user — but still commit and push everything else first.
- Max 5 rounds per phase. If not clean by round 5, report and wait for instruction.
- **Never commit directly to the original PR's head branch in Mode B.** All commits go to the review branch only.
- **Never open a fix branch or fix PR for someone else's PR (Mode B).** Always deliver fixes as a diff comment on the original PR.
- **Never save the blast radius report to disk.** Use findings in-memory only.
- If you need to read or summarize something, consider using Haiki in a sub-agent to reduce token wastage.

---

## Final step

After the review is fully complete (all phases done, comment posted, worktree cleaned up), output this line as the last thing in your response:

```
/prompt_clean_up_topic
```
