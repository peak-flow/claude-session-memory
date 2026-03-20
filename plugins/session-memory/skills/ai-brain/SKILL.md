---
name: ai-brain
description: Use when the user asks to "ai-brain", "update ai-brain", "build brain", "summarize checkpoints", "create ai-brain", "read checkpoints", "what have I done here", or wants to consolidate ai-checkpoint files into a single ai-brain.md project knowledge file.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, Agent
---

# AI Brain — Project Knowledge Consolidator

Consolidate all `ai-checkpoint-*` files in a project into a single `ai-brain.md` — the definitive project context file for future sessions.

## Modes

### Mode 1: Update (default)

**Trigger**: `/ai-brain` or `/ai-brain update`

Creates or updates `ai-brain.md` in the current directory by reading all checkpoint files and synthesizing them.

#### Step 1: Discover Checkpoints

Glob for `ai-checkpoint-*` files in the current working directory. Sort chronologically.

If no checkpoint files found:
- Check if `ai-brain.md` already exists — if so, tell the user it's already up to date with no new checkpoints
- If neither exists, tell the user there's nothing to consolidate and suggest running `/snap-checkpoint` first
- Stop

#### Step 2: Read All Sources

Read ALL of these (in parallel where possible):
- Every `ai-checkpoint-*` file found
- Existing `ai-brain.md` (if present) — to preserve any manually-added content
- `CLAUDE.md` or `README.md` in the directory (if present) — for project context
- **Current session context** — review the current conversation for any work done this session that isn't yet captured in a checkpoint file. Treat this as an implicit "latest checkpoint" when synthesizing.

#### Step 3: Check for New Content

Compare the checkpoint files against what's already documented in `ai-brain.md`:
- If `ai-brain.md` exists, identify which checkpoints are already summarized vs. new
- If no `ai-brain.md` exists, all checkpoints are new

If no new checkpoints since last update, inform user and stop (unless they explicitly asked for a full rebuild).

#### Step 4: Synthesize

Generate `ai-brain.md` using this structure:

```markdown
# AI Brain — <Project Name>

**Path**: `<absolute path>`
**Purpose**: <1-2 sentence project purpose derived from checkpoints>
**Last updated**: <today's date>
**Checkpoints consolidated**: <count>

---

## What This Project Is For

<3-5 bullet points summarizing the project's purpose, derived from all checkpoints>

---

## Key Things Built / Done

| What | When | Status |
|------|------|--------|
| <item> | <date> | <Done/In Progress/Designed> |

<Table rows extracted from ALL checkpoints, deduplicated, most recent status wins>

---

## Architecture & Key Decisions

<Bullet list of important architectural decisions extracted from "Key Decisions" sections of checkpoints. Format: **Decision**: <what> — **Reason**: <why>>

---

## Files & Locations

| File/Path | Purpose |
|-----------|---------|
| <path> | <what it does> |

<Deduplicated from "Files Modified/Created" sections across all checkpoints. Only include files that still matter — skip intermediate/temporary files.>

---

## Tech Stack

<Bullet list of technologies, frameworks, tools used in this project>

---

## Connected Projects

| Project | Relationship |
|---------|-------------|
| <project> | <how it relates> |

<Only include if checkpoints reference other projects>

---

## Open Next Steps

<Consolidated list of unfinished next steps from the MOST RECENT checkpoints. Remove items that were completed in later checkpoints.>

---

## Constraints & Gotchas

<Important constraints, known issues, things to watch out for. Deduplicated from all checkpoints.>

---

## Session History

| Date | Checkpoint | Summary |
|------|-----------|---------|
| <date> | <filename> | <TL;DR from checkpoint> |

<One row per checkpoint file, chronological order. This is the index of all consolidated checkpoints.>
```

#### Step 5: Write

- If `ai-brain.md` does not exist: Write the full file
- If `ai-brain.md` exists: Update it, preserving any sections that were manually added (sections not in the template above). Merge new checkpoint data into existing sections.

#### Step 6: Report

Tell the user:
- How many checkpoint files were consolidated
- Whether this was a create or update
- Suggest: "You can now safely archive or delete the checkpoint files if you want to reduce clutter."

---

### Mode 2: Read

**Trigger**: `/ai-brain read`

Read-only summary of project knowledge without writing anything.

#### Step 1: Check Sources

Check for (in order of preference):
1. `ai-brain.md` — if exists and recent, present it
2. `ai-checkpoint-*` files — if no brain file, read these

If neither exists, tell the user there's no project knowledge captured yet.

#### Step 2: Present Summary

If `ai-brain.md` exists:
- Read and present it to the user
- Check if there are checkpoint files newer than ai-brain.md's last update date
- If yes, note: "There are N new checkpoints since last brain update. Run `/ai-brain` to consolidate."

If only checkpoint files exist:
- Read all of them
- Present a quick summary: project purpose, what was built, current state, open next steps
- Suggest: "Run `/ai-brain` to save this as a persistent ai-brain.md file."

---

## Guidelines

- **Deduplication is critical**: Checkpoints overlap heavily. The brain file must be concise, not a concatenation.
- **Most recent wins**: If a checkpoint says something is "in progress" but a later one says "done", use "done".
- **Preserve manually-added content**: If the user added sections to ai-brain.md that aren't from checkpoints, keep them.
- **Project-agnostic**: This works in ANY directory with checkpoint files, not just claude-playground.
- **No checkpoint deletion**: Never delete checkpoint files. Only suggest the user can if they want.
- **Keep it scannable**: Use tables over paragraphs. Future Claude sessions will read this file for context.
