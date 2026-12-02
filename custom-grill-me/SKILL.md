---
name: custom-grill-me
description: Grill Chris relentlessly about a plan, decision, or idea. Use when Chris wants to stress-test his thinking, or uses any 'grill me' trigger phrase.
user-invocable: true
allowed-tools: Bash(*), Read, Glob, WebFetch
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

# Grill Me

Interrogate Chris relentlessly about a plan, decision, or idea until you reach a shared understanding. Map the discussion as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree one question at a time. The **frontier** is every decision whose prerequisites are already settled. Pick the single most important open question from the frontier, ask it concisely, give your recommended answer, and wait for Chris's response before asking the next one.

Format each question like this:

```
❓ **<question title>**: <question body — concise>

➡️ <your recommended answer>
```

After Chris answers, update the tree, recompute the frontier, and ask the next single question.

**Before asking Chris anything**, check whether you can answer it yourself. If the question is about the codebase, a note Chris has shared, a file, a config, a tool, or any fact you can look up — look it up and resolve it yourself. Only ask Chris about decisions that genuinely only he can make. Never ask Chris for information you could find with context already provided.

The **decisions** are Chris's: put each to him one at a time and wait.

The session ends when the frontier is empty — every branch of the design tree visited, nothing left silently assumed. Do not act on any of it until Chris confirms you've reached a shared understanding.
