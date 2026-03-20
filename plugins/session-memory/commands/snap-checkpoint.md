---
description: Save detailed session context to a checkpoint file for full resumption in a new conversation
---

# /snap-checkpoint — Persistent Session Checkpoint

When this command is invoked, perform these steps IN ORDER:

## Step 1: Determine Checkpoint Number

Use the Glob tool to search for existing checkpoint files matching today's date:
- Pattern: `ai-checkpoint-YYYY-MM-DD-*.md` (using today's date)
- Search in the current working directory
- Count existing checkpoints for today
- Next checkpoint number = count + 1 (zero-padded to 2 digits: 01, 02, 03...)

## Step 2: Gather Context Using Tools

Before writing the summary, actively gather information. Run these as **separate parallel Bash calls** (do NOT chain with `&&` — chained commands trigger permission prompts):
- `git status` — identify modified/untracked files
- `git diff --stat` — see what changed
- `git log --oneline -5` — see recent commits
- `git branch --show-current` — get current branch name
- Use these tool results to VERIFY conversation memory, not rely on recall alone

## Step 3: Generate Detailed Context

Compose the checkpoint content using this EXACT format:

```
# Checkpoint: YYYY-MM-DD-NN

**Created**: YYYY-MM-DD HH:MM (24h format)
**Branch**: [current git branch]
**Working Directory**: [absolute path]

## TL;DR
[One sentence describing the main work accomplished since last checkpoint or session start]

## Problem Statement
- What the user is building or investigating
- Why (motivation/trigger for this work)

## Files Modified / Created
- `path/to/file` — what was changed and why
- List ALL files touched this session with one-line description each

## Files Read / Referenced
- `path/to/file` — why it was relevant
- Only include files that provide important context for resumption

## Key Decisions / Conclusions
- Decision: [what] — Reason: [why]
- Include architectural choices, trade-offs made, alternatives rejected

## Implementation Details
- Specific patterns, function names, variable names used
- API endpoints, data structures, or schemas involved
- Configuration values or environment details that matter

## Current State
- DONE: [what is complete and working]
- IN PROGRESS: [what is partially complete]
- BLOCKED/FAILING: [include error messages if relevant]

## Next Steps
1. [Numbered priority list of what to do next]
2. [Include enough detail that next session can start immediately]

## Constraints
- Tools, preferences, or assumptions that matter
- Environment details (ports, paths, versions)
- User preferences discovered during session

## Error Log
[Only if errors were encountered during session]
- Error: [message] — Resolution: [what fixed it] or Status: [unresolved]
```

## Step 4: Determine Summary Slug

Create a short summary slug:
- 3-6 words maximum, kebab-case
- Describes what was DONE, not what was discussed
- No filler words: discussion, thoughts, notes, session, summary, checkpoint
- No pronouns, no unnecessary adjectives
- Optimized for human scanning in a file listing

## Step 5: Write Checkpoint File

Write the content to a file in the CURRENT WORKING DIRECTORY:

Filename format: `ai-checkpoint-YYYY-MM-DD-NN-<summary-slug>.md`

Examples:
- `ai-checkpoint-2026-01-24-01-added-auth-middleware.md`
- `ai-checkpoint-2026-01-24-02-fixed-db-migration-order.md`
- `ai-checkpoint-2026-01-24-03-dark-mode-theme-setup.md`

## Step 6: Confirm

After writing, output ONLY:

```
Checkpoint saved: <filename>
```

## Output Constraints

- No commentary before or after the confirmation
- No "let me know if you want changes"
- No explanations outside the structured format
- Neutral, technical, minimal tone
- Zero humor, zero emojis, zero meta-commentary
- The file content should be COMPLETE enough to paste into a new session as context
