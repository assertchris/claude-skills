---
name: custom-usage-statusline
description: Set up a Claude Code statusline that shows session (5h) and weekly (7d) usage limit percentages. Use when user asks to set up usage statusline, show usage limits, or configure usage display.
user_invocable: true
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

# Usage Statusline Setup

This skill configures Claude Code's statusline to display your usage limits (session 5h / weekly 7d) alongside the context window bar.

## What It Does

1. **Reads your OAuth token** from the system keychain (no separate login needed)
   - **macOS**: Reads from the macOS Keychain via `security find-generic-password`
   - **Linux**: Reads from GNOME Keyring via `secret-tool`, with fallback to `~/.claude/.credentials.json`
2. **Calls the usage API** (`GET https://api.anthropic.com/api/oauth/usage`) with a 3-second timeout
3. **Caches the response** at `/tmp/claude-statusline-usage.json` for 60 seconds to avoid hammering the API
4. **Displays** context, session, and week percentages in the statusline, each color-coded green/yellow/red based on usage level
5. **Fails gracefully** — if the token is missing, the API is unreachable, or anything errors, the usage section is simply omitted

## Requirements

- `jq` must be installed
- `curl` must be installed
- A valid Claude AI OAuth session (you must be logged into Claude Code)

## Instructions

When the user invokes this skill, do the following:

### Step 1: Copy the statusline script

Copy the companion script from this skill's directory to `~/.claude/statusline-command.sh`:

1. Read the file `statusline-command.sh` from this skill's base directory (shown at the top of the skill prompt)
2. Write its contents to `~/.claude/statusline-command.sh`

### Step 2: Configure settings.json

Ensure `~/.claude/settings.json` contains the statusline configuration. If the file already exists, merge in the statusline key without overwriting other settings:

```json
{
  "statusLine": {
    "type": "command",
    "command": "sh ~/.claude/statusline-command.sh"
  }
}
```

Use the absolute path with `$HOME` expanded (e.g. `sh /Users/username/.claude/statusline-command.sh`).

### Step 3: Verify

Run the script with test input to confirm it works:

```sh
echo '{"model":{"display_name":"Opus 4.6"},"context_window":{"used_percentage":42}}' | sh ~/.claude/statusline-command.sh
```

The output should show the model name, context bar, and (if authenticated) usage percentages.

## Sharing

To share this with colleagues:
1. Copy the `~/.claude/skills/custom-usage-statusline/` directory to their `~/.claude/skills/` folder
2. They can then run `/usage-statusline` in Claude Code to set it up
