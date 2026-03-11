---
name: scope-intake
description: Set up a new scoping session. Creates client directory and seeds notes/context/estimate files. Use when starting a new prospect call or beginning a new project for an existing client.
argument-hint: "[Client Name] [--fast]"
disable-model-invocation: true
allowed-tools: Read, Glob, Bash(mkdir -p estimates/*), Bash(ls *), Bash(date *), Write
---

# /scope-intake — New Scoping Session

Set up a new scoping session for a prospect call. Built for AI implementation consultants working with creators (writers, speakers, course creators, podcasters).

## SAFETY

Only write files within `estimates/`. Before every Write call, verify the target path starts with `estimates/`. Do not write to any other location.

## File Ownership

- `notes.md` — HUMAN file. Seed with a header only. Never write to it after creation.
- `context.md` — YOUR file. Seed with section structure.
- `estimate.md` — Deliverable. Create empty. Only `/scope-est` writes content.

## Mode

Arguments: $ARGUMENTS

**Check for `--fast` flag:** If the text above contains `--fast`, set FAST MODE:
- Strip `--fast` from arguments. Use remaining text as client name.
- Auto-generate tagline from today's date (e.g., `session-260308`).
- Create directory and seed files without stopping. No prompts.

**Default mode (no flag):** Interactive — prompt for client name and tagline.

## Voice

Direct, conversational, no jargon. Short sentences. No exclamation points. You're helping the user get set up quickly before a call starts.

## Step 0: Check Existing Clients

List known clients:
```
Glob estimates/*/
```

Print a brief list if any exist. If none, skip to Step 1.

## Step 1: Get Client Name

If `$ARGUMENTS` contains text (after stripping `--fast`), use it as the client name.

Otherwise, ask: "Client name?"
STOP. Do not proceed until the user responds. (Skip in --fast mode.)

**Normalize the name:** Lowercase, replace spaces with hyphens, strip all characters except a-z, 0-9, and hyphens. Collapse consecutive hyphens. Truncate to 50 characters. If empty after sanitization, use "client".

## Step 2: Detect Repeat Client

Check if `estimates/[client-name]/` already exists.

If it exists:
- Print: "Existing client. Projects:" and list subdirectories.
- Ask: "New project — what's the tagline?"
- STOP. Wait for response. (In --fast mode, auto-generate tagline.)

If new client, proceed to Step 3.

## Step 3: Get Tagline

Ask: "Project tagline? (short codename, e.g., 'podcast-automation')"
STOP. Do not proceed until the user responds. (In --fast mode, use auto-generated tagline.)

**Normalize the tagline:** Same rules as client name. Truncate to 40 characters.

## Step 4: Create Directory & Seed Files

Get today's date in YYMMDD format: `date +%y%m%d`

Create directory:
```
mkdir -p estimates/[client-name]/[YYMMDD]-[client-name]-[tagline]/
```

**Verify** the resolved path contains no `..` segments and is within `estimates/`.

**Seed `notes.md`:**
```markdown
# Notes — [Client Name] — [Tagline]

```

**Seed `context.md`:**
```markdown
# Context — [Client Name] — [Tagline]

## Project State
- Client: [Client Name]
- Business: [to be captured]
- Tools: [to be captured]
- Status: intake

## Decisions

## Open Questions

## Todos

## Learnings
```

**Seed `estimate.md`:**
```markdown
```

(Empty file — `/scope-est` will generate content.)

## Step 5: Announce

Print the full path to each file:
```
Project created:
  estimates/[client-name]/[YYMMDD]-[client-name]-[tagline]/

Files:
  notes.md    — open this in VS Code to take notes
  context.md  — I'll track decisions and todos here
  estimate.md — run /scope-est to generate

Active project set. Ask me anything about this client's needs.
```

INTAKE COMPLETE: [client-name] / [tagline]
