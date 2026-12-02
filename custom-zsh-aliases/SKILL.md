---
name: custom-zsh-aliases
user-invocable: true
description: Adds custom zsh aliases and functions (change, branches, gs, gd, nah) to ~/.zshrc. Use when user asks to set up zsh aliases, install shell aliases, or configure a new machine with standard shell shortcuts.
allowed-tools: Bash(grep, cat, source), Read, Edit, AskUserQuestion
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

# Zsh Aliases & Functions Setup

This skill adds standard zsh aliases and the `branches` function to `~/.zshrc` on a new machine.

## Aliases & Functions to Install

```zsh
alias change='vim ~/.zshrc && source ~/.zshrc'
alias gs="git status"
alias gd="git diff"
alias nah="git reset --hard HEAD"

branches() {
  git checkout main &&
  git fetch --prune &&
  git pull &&

  gone=$(
    git for-each-ref --format='%(refname:short) %(upstream:track)' refs/heads \
    | awk '$2=="[gone]"{print $1}'
  )

  if [[ -n "$gone" ]]; then
    echo "Deleting gone branches:"
    for b in ${(f)gone}; do
      echo "  - $b"
      git branch -D "$b"
    done
  else
    echo "No gone branches to delete."
  fi

  git branch -v
}
```

## Process

### Step 1: Read ~/.zshrc

Read the user's `~/.zshrc` file to understand its current contents.

### Step 2: Replace or Add Entries

For each alias and function:
- If it already exists in `~/.zshrc`, **overwrite it** with the version from this skill using the Edit tool.
- If it does not exist, append it.

Group any newly appended entries in a clearly marked block:

```zsh
# Custom aliases and functions
<new entries here>
```

### Step 3: Source

Run `source ~/.zshrc` using the Bash tool to activate the changes immediately.

## Notes

- The `branches` function checks out `main`, prunes remote tracking branches, and deletes local branches whose upstream is gone
- The `change` alias opens `~/.zshrc` in vim and re-sources it after editing
