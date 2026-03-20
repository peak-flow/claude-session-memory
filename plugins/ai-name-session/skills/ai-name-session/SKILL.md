---
name: ai-name-session
description: Use when the user asks to "name this session", "ai-name-session", "suggest session name", "rename session", "what should I call this", or wants an AI-generated descriptive name for the current Claude Code conversation.
allowed-tools: Bash, Read, Glob
---

# AI Name Session — Smart Conversation Namer

Analyze the current session's conversation and suggest concise, descriptive names. Output ready-to-use `/rename` commands.

## Step 1: Find the Session Transcript

Use Bash to find the most recently modified `.jsonl` file for this project:

```bash
ls -t ~/.claude/projects/*/*.jsonl 2>/dev/null | head -1
```

If no transcript found, fall back to Step 1b.

### Step 1b: Fallback — Use Conversation Context

If no JSONL transcript is accessible, use your current conversation context (the messages exchanged so far in this session) as the source material. Skip to Step 3.

## Step 2: Extract Key Topics

Use Bash with jq to extract user prompts and assistant text (skip tool calls, thinking blocks, system messages):

```bash
jq -r '
  select(.type == "user" or .type == "assistant") |
  if .type == "user" then
    "USER: " + (.message.content // "" | if type == "array" then [.[] | select(.type == "text") | .text] | join(" ") else tostring end)
  elif .type == "assistant" then
    "CLAUDE: " + ([.message.content[] | select(.type == "text") | .text] | join(" ") | .[0:200])
  else empty end
' TRANSCRIPT_PATH 2>/dev/null | head -80
```

Replace `TRANSCRIPT_PATH` with the path from Step 1. The `head -80` keeps it token-efficient — we only need enough to identify the session's theme, not the full transcript.

## Step 3: Analyze and Name

From the conversation content, identify:
- **Primary task**: What was the main thing worked on?
- **Key artifacts**: What was built, fixed, or created?
- **Domain**: What area of the codebase or project?

## Step 4: Generate 5 Name Suggestions

Generate exactly 5 names following these rules:

**Format**: `lowercase-kebab-case`, 3-6 words max
**Style**: `<action>-<subject>-<detail>`

**Good names**:
- `build-session-naming-skill`
- `fix-auth-middleware-token-leak`
- `map-full-pipeline-refactor`
- `deploy-site-toc-integration`
- `explore-claude-hooks-setup`

**Bad names** (avoid):
- `session-2026-03-20` (dates are meaningless)
- `various-tasks` (too vague)
- `work-on-stuff` (not descriptive)
- `build-and-fix-and-deploy-and-test` (too long)

**Action verbs to use**: build, fix, add, refactor, explore, setup, migrate, design, debug, create, update, deploy, configure, analyze, document

## Step 5: Present Options

Output in this exact format:

```
Session analysis: <1 sentence summary of what was done>

Suggested names:
  1. <name-one>
  2. <name-two>
  3. <name-three>
  4. <name-four>
  5. <name-five>

Pick a number or type your own, then run:
  /rename <name>
```

## Step 6: If User Picks a Number

If the user responds with a number (1-5), output:

```
Run this:
/rename <selected-name>
```

If the user provides their own name, output:

```
Run this:
/rename <their-name>
```

## Constraints

- Do NOT attempt to run `/rename` — it's a built-in CLI command that only the user can invoke
- Keep analysis fast — read minimal transcript, don't over-analyze
- Names should be specific enough that you'd know what the session was about 2 weeks later
- If the session covered multiple unrelated topics, name it after the primary/largest task
- Never include dates, session IDs, or generic words like "session" or "conversation" in the name
