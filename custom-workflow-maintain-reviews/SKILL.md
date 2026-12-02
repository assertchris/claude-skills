---
name: custom-workflow-maintain-reviews
description: Show in-flight PR reviews (started but not resolved), with cleanup options for merged/closed PRs.
user-invocable: true
allowed-tools: Bash(gh pr view:*), Bash(gh pr list:*), Bash(git worktree list:*), Bash(git worktree remove:*), Bash(git push:*), Bash(git branch:*), Bash(ls:*), Bash(curl:*), mcp__friday__friday_pr_review_resolve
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

# Review Status

## Step 1: Fetch all `pr.review.started` events

Use `curl` to GET `$FRIDAY_API_URL/v1/events?type=pr.review.started` with `Authorization: Bearer $FRIDAY_API_TOKEN`. The response is a plain JSON array (not a paginated object). Extract all `source_id` values (PR URLs) with their `payload` and `occurred_at`.

## Step 2: Fetch all `pr.review.resolved` events

Same approach for `type=pr.review.resolved`. The response is also a plain array. Collect resolved `source_id` values.

## Step 3: Derive in-flight reviews

Subtract resolved source_ids from started source_ids. The remainder is the in-flight set. If there are none, report "No in-flight PR reviews." and stop.

## Step 4: For each in-flight PR, gather state

For each in-flight PR URL:
- Run `gh pr view <pr-url> --json state,title,number,headRepositoryOwner,headRepository,mergedAt,closedAt,reviews,commits` to get current PR state (open / merged / closed).
- Extract `repo` as `<headRepositoryOwner.login>/<headRepository.name>` from the response.
- Extract `number` from the response (or parse it from the URL as fallback).
- Check worktree: run `ls /tmp/review-<number>` — note whether it exists (✓) or not (—).
- Check branch: run `git -C /home/friday/Code/friday.assertchris.dev branch --list "review/<number>-*"` — note whether any match (✓) or not (—).
- **Feedback addressed check** (open PRs only): From the `reviews` array, find the most recent review submitted by the `friday` account (author.login == "friday"). From the `commits` array, find the most recent commit (`committedDate`). If there is at least one commit whose `committedDate` is newer than the `submittedAt` of Friday's last review, mark this PR as `needs_approval = true`.

## Step 5: Render summary

Print a markdown table with columns: `PR`, `State`, `Worktree`, `Branch`, `Started`, `Action Needed`.

Example:
```
| PR | State | Worktree | Branch | Started | Action Needed |
|---|---|---|---|---|---|
| [fix-auth #42](https://...) | merged | /tmp/review-42 ✓ | review/42-fix-auth ✓ | 2026-08-20 | — |
| [add-search #51](https://...) | open | — | — | 2026-08-22 | — |
| [update-nav #55](https://...) | open | — | — | 2026-08-23 | ⚠️ Approve |
```

Use the PR title and number from the `gh pr view` output. Format the `Started` date as `YYYY-MM-DD` from `occurred_at`.

For any PR where `needs_approval = true`, set `Action Needed` to `⚠️ Approve` in the table. After the table, print a dedicated callout section listing each such PR:

```
### PRs ready for your approval

The following PRs had feedback addressed since your last review — go approve them manually:
- [update-nav #55](<url>)
```

## Step 6: Offer cleanup for completed PRs

For each PR whose state is `merged` or `closed`, list the available cleanup actions:
- If worktree exists: `rm -rf /tmp/review-<number>` (these are plain checkout directories, not registered git worktrees)
- If branch exists: `git -C /home/friday/Code/friday.assertchris.dev branch -D review/<number>-<slug>` and `git push origin --delete review/<number>-<slug>` (only if the remote branch exists)
- Call `friday_pr_review_resolve` with the PR URL to drop it from future status runs

Ask Chris which cleanups to perform, then execute only the approved ones.
