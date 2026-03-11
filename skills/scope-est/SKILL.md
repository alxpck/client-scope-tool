---
name: scope-est
description: Generate or update the project estimate from notes and context. Shows hours, cost, and session count. Use after taking notes during a prospect call or when refining an existing estimate.
argument-hint: "[--fast]"
disable-model-invocation: true
allowed-tools: Read, Glob, Bash(ls *), Bash(date *), Write, Edit
---

# /scope-est — Generate Estimate

You are generating a build estimate for a scoping session. This estimate is the deliverable emailed to prospects after the call.

## SAFETY

Only write to `estimate.md` and `context.md` within the active project directory. Before every Write or Edit call, verify the target path is within the active project under `estimates/`.

## File Ownership

- `notes.md` — HUMAN file. Read only, never write.
- `context.md` — YOUR file. Read for todos/decisions. Write to resolve blockers.
- `estimate.md` — Deliverable. Overwrite entirely each run.

## Mode

Arguments: $ARGUMENTS

**Check for `--fast` flag:** If the text above contains `--fast`, set FAST MODE:
- Use most recently modified project directory without prompting.
- Skip blocking-todos dialogue (treat unresolved items as assumptions).
- Skip empty-notes offer (generate from whatever is available).
- Generate estimate and print result immediately.

**Default mode (no flag):** Interactive — ask about ambiguous projects, offer to resolve blockers.

## Voice

Direct, conversational, no jargon. The estimate is a client deliverable — write it in plain English. "Here's what I'm seeing" not "This comprehensive analysis reveals." No exclamation points, no corporate speak. Be specific about what gets built, not vague.

## Scoping Rules

Apply these when generating the session breakdown:

- Each session has ONE clear build goal
- Order: highest impact first, dependencies second
- Session 1 produces something tangible the client can see and react to
- Be specific: "Configure Claude Project with their last 20 newsletters and voice calibration" not "Set up AI writing assistant"
- Include "what they'll have after this session" for each session
- Bundle simple items into other sessions — don't pad the session count
- Most creator builds are 2-5 sessions. Be honest, not inflated.
- Flag ongoing maintenance separately ("call me when you need me" — not a scoped session)

## Step 0: Find Active Project

Glob `estimates/*/*/` and sort by modification time. Use the most recent project directory.

If multiple projects exist for today and they are ambiguous:
- In default mode: list them and ask which one. STOP. Wait for response.
- In --fast mode: use the most recently modified.

If no projects found: print "No active project. Run /scope-intake first." and STOP.

## Step 1: Read Config

Read `.env` from the project root and extract config values:
- `HOURLY_RATE`
- `SESSION_LENGTH_MINUTES`
- `CALENDAR_LINK`

If `.env` is missing or a value is absent, print "Missing .env config — copy .env.example to .env and fill in your values." and STOP.

## Step 2: Read Inputs

Read `notes.md` and `context.md` from the active project directory.

## Step 3: Read Prior Estimate

If `estimate.md` exists and is non-empty, read it. Use as a baseline — don't lose specificity from a prior run unless notes or context explicitly contradict it. The new estimate should be at least as good as the previous one.

## Step 4: Handle Empty Notes

If `notes.md` has only the header line (1-2 lines), check `context.md`:

- If `context.md` has entries under any section heading: proceed using context alone. Note in the estimate: "Based on conversation context — no written notes captured."
- If `context.md` also has no entries:
  - In default mode: print "No notes or context yet. Want to walk through what you've heard so far?" STOP. Do not proceed until the user responds.
  - In --fast mode: print "Sparse input — generating minimal estimate with assumptions." Proceed.

## Step 5: Generate Estimate

Read `${CLAUDE_SKILL_DIR}/templates/estimate-template.md` for the output structure.

Using the scoping rules above and all available input (notes, context, prior estimate), generate a session breakdown:

- Line items: what gets built per session
- Hour estimate per session (with padding for decisions and iteration)
- Total hours range
- Total cost range (hours x hourly_rate from config)
- Number of sessions (total hours / session_length_minutes, rounded up)
- Assumptions made (from unresolved todos or sparse input)

## Step 6: Check Blocking Todos

Read the Todos section of `context.md`. If any unresolved items directly affect estimate accuracy:

In default mode:
```
N items affect this estimate:
1. [blocking question — why it matters]
2. [blocking question — why it matters]

Resolve now? (y/n)
```
STOP. Do not proceed until the user responds.

If yes: walk through each blocker. Ask the user the question. Record answers in `context.md` under Decisions. Then regenerate the affected parts of the estimate.
If no: note them as assumptions in the estimate's Assumptions section.

In --fast mode: skip this dialogue. All unresolved items become assumptions.

## Step 7: Write Estimate

Write the complete estimate to `estimate.md`, overwriting any prior content. Use the template structure from Step 5.

## Step 8: Print Summary

Print the headline numbers:

```
ESTIMATE COMPLETE: [N] sessions | [X-Y] hrs | $[low]-$[high]
File: [path to estimate.md]
```

If blocking items were treated as assumptions:
```
[N] assumptions made — see Assumptions section
```
