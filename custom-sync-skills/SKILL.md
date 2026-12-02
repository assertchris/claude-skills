---
name: custom-sync-skills
user-invocable: true
description: Syncs global Claude skills to/from the remote git repo. Commits local changes with descriptive messages, pushes, and pulls remote changes. Use when user asks to sync skills, save skills, push skills, or pull skills.
allowed-tools: Bash(git -C *), Read, Glob, AskUserQuestion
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

# Sync Skills

This skill syncs the global skills directory (`~/.claude/skills/`) with its remote git repo so skills are shared across machines.

**Order matters: commit first, then pull, then push.** `git pull --rebase` refuses to run while there are uncommitted changes, so local changes are committed before the pull. Do not try to pull with a dirty working tree.

## Process

### Step 1: Check Status

```bash
git -C ~/.claude/skills status
```

Show Chris what's changed locally.

### Step 2: Make Sure the Remote Uses SSH

HTTPS remotes cannot authenticate non-interactively on this machine (no stored credentials, and git cannot prompt), so every push over HTTPS fails with `could not read Username`. The remote must use SSH.

```bash
git -C ~/.claude/skills remote get-url origin
```

If the URL starts with `https://github.com/`, convert it to the SSH form and set it, with no confirmation needed:

```bash
git -C ~/.claude/skills remote set-url origin git@github.com:<owner>/<repo>.git
```

For example, `https://github.com/assertchris/claude-skills.git` becomes `git@github.com:assertchris/claude-skills.git`. If the URL is already SSH, change nothing. If there is no `origin` remote, skip the pull in Step 5 (first push).

### Step 3: Scan for Sensitive Content

Before committing, review every changed/new file for sensitive content. Read each file that would be committed (or read its diff) and look for:

- API keys, tokens, secrets, passwords (e.g. patterns like `sk-`, `ghp_`, `Bearer`, `password`, `secret`, `token` followed by actual values)
- Hardcoded URLs to internal/private services
- Usernames or credentials embedded in commands
- Absolute paths that reveal private directory structures (e.g. `/home/user/private-project/`)
- Any content that looks like it shouldn't be in a public repo

If anything questionable is found, use AskUserQuestion to show Chris exactly what was found and which file it's in. List each finding and ask for confirmation before proceeding. If Chris says no, skip that file.

If nothing sensitive is found, proceed silently.

### Step 4: Commit Local Changes

For each changed or new skill, create a separate commit with a descriptive message. Use `git diff` and `git status` to understand what changed.

**What gets committed:** every skill, meaning a directory containing a `SKILL.md`, and repo-level config files at the repo root such as `.gitignore`. Untracked directories that are not skills and not ignored are never committed. Leave them alone and mention them in the report. (`synced/` is listed in `.gitignore`, so it never appears.)

Repo-level files at the root (for example `.gitignore`) get their own commit with a message like `Add .gitignore: <what it does>` or `Update .gitignore: <what changed>`.

**Commit message patterns:**
- New skill: `Add <skill-name> skill`
- Modified skill: `Update <skill-name>: <brief description of what changed>`
- Deleted skill: `Remove <skill-name> skill`

If multiple files changed within one skill, group them in a single commit. If multiple skills changed, make separate commits per skill.

End every commit message with the co-author line for the current model.

```bash
git -C ~/.claude/skills add <skill-name>/
git -C ~/.claude/skills commit -m "<message>

Co-Authored-By: <current model name> <noreply@anthropic.com>"
```

If there are no changes to commit, skip this step.

### Step 5: Pull Remote Changes

The working tree is now clean, so the rebase can run:

```bash
git -C ~/.claude/skills pull --rebase origin main
```

If the remote doesn't exist yet (first push), skip this step. If it reports conflicts, see "Merge Conflicts" below.

### Step 6: Push

```bash
git -C ~/.claude/skills push -u origin main
```

If the push fails with an authentication error and the remote is still HTTPS, go back to Step 2, fix the remote, and push again. If it fails over SSH, stop and report the exact error to Chris.

### Step 7: Verify

Do not trust the push output. Confirm against the remote:

```bash
git -C ~/.claude/skills fetch origin
git -C ~/.claude/skills status -sb
git -C ~/.claude/skills rev-parse --short HEAD
git -C ~/.claude/skills rev-parse --short origin/main
```

Run the two `rev-parse` commands separately: `--short` accepts only one revision, so passing both in a single call fails with `Needed a single revision`.

The branch must show neither `ahead` nor `behind`, and `HEAD` and `origin/main` must be the same commit. If they differ, the sync is not done: say so and stop.

### Step 8: Report

Summarize what was synced: how many skills committed, pushed, and/or pulled, and the final commit on `origin/main`. Mention any untracked non-skill directories that were left alone.

## Edge Cases

### No Remote Branch Yet (First Push)

If `git pull` fails because there's no remote branch, skip the pull and just push after committing.

### No Changes

If there are no local changes and pull brings nothing new, inform Chris everything is already in sync.

### Merge Conflicts

If pull --rebase encounters conflicts, abort the rebase and inform Chris. Do not resolve conflicts automatically.

```bash
git -C ~/.claude/skills rebase --abort
```

## Don'ts

1. **DON'T** force push
2. **DON'T** resolve merge conflicts automatically — inform Chris and abort
3. **DON'T** commit unrelated files. Skill directories and repo-level config files at the root (such as `.gitignore`) are fine to commit; anything else outside a skill directory is not
4. **DON'T** modify any skill content during sync — only commit what's already there
5. **DON'T** try to pull while there are uncommitted changes — commit first (Step 4 comes before Step 5 for this reason)
6. **DON'T** stop and ask Chris about an HTTPS remote — Step 2 already says exactly what to do
7. **DON'T** report the sync as done before Step 7 has confirmed `HEAD` equals `origin/main`
