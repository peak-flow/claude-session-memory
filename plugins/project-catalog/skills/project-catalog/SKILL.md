---
name: project-catalog
description: This skill should be used when the user asks to "catalog this project", "project-catalog", "add to catalog", "what is this project", "index this folder", "search my projects", "find project", or wants to save a description of what a project folder is about to a searchable catalog.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion
---

# Project Catalog

Maintain a searchable catalog of project folders. Each entry captures what the project is, its tech stack, tags, status, and a rich summary powered by AI context file awareness.

## Storage

- **JSON**: `~/.claude/project-catalog/catalog.json` — machine-readable, searchable
- **Markdown**: `~/.claude/project-catalog/catalog.md` — human-browsable with full project sections

## Modes

### Mode 1: Catalog a Project

**Trigger**: `/project-catalog` (current directory) or `/project-catalog <folder>` (target folder)

#### Step 1: Determine Target Folder

- If arguments contain a folder name or path, use that as the target
  - If a full path, use it directly
  - Otherwise, check if it exists relative to the current directory or home directory
- If no arguments, use the current working directory

Verify the target folder exists. If not, report the error and stop.

#### Step 2: Check for Existing Entry

Read `~/.claude/project-catalog/catalog.json`. If the target folder already has an entry:

Present the existing entry and ask:
- **Update** — Re-catalog with fresh information
- **Skip** — Keep existing entry as-is

If the file doesn't exist or is empty, initialize it as an empty JSON array `[]`.

#### Step 3: Gather Context

Use this priority order to understand the project. Stop once you have enough to write a good summary.

**a. Conversation context first.**
If this session has been actively working in or discussing the target project, use that context. This is the fastest and richest source — skip to Step 4.

**b. AI context files.**
These files contain rich project knowledge from previous sessions. Search in the target folder:

1. **`ai-brain*`** — Richest source. Read this first if it exists. Contains consolidated project knowledge, architecture decisions, tech stack, key files, and history.
2. **`ai-checkpoint*`** — Session snapshots. Read the latest 1-2 for recent context. Look at filenames of others for topic coverage.
3. **`ai-conversation*`** — Session logs. Skim filenames for topic breadth; only read if brain/checkpoints are missing.
4. **`pf-docs/`** — Documentation output. Check if directory exists and skim contents.

If AI context files provide sufficient understanding, skip to Step 4.

**c. Standard project files.**
Read files in this priority order (stop once sufficient context is gathered):
1. `README.md` or `README.*`
2. `package.json`, `composer.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`
3. `docker-compose.yml`, `Dockerfile`
4. `.env.example`
5. Top-level source files (first 2-3 files in `src/`, `app/`, or root)

**d. Ask the user — fallback.**
If none of the above provides enough context, ask the user to describe the project.

#### Step 4: Generate Entry

From the gathered context, produce:

```json
{
  "name": "folder-name",
  "path": "/absolute/path/to/folder",
  "summary": "Rich summary — as long as needed to understand the project",
  "tech": ["python", "fastapi", "sqlite"],
  "tags": ["ai-agent", "api", "experiment"],
  "status": "active",
  "cataloged": "YYYY-MM-DD",
  "updated": "YYYY-MM-DD"
}
```

Field guidelines:
- **name**: The folder name exactly as it appears
- **path**: Full absolute path
- **summary**: Write as much as needed to understand the project. Could be 1-2 sentences for a simple script, or a full paragraph for a complex project. Focus on what it does, why it exists, and what makes it notable. Do not pad with filler — be concise but complete.
- **tech**: Array of technologies detected (languages, frameworks, databases, tools)
- **tags**: Array of searchable category tags. Use consistent tags across entries:
  - Type: `ai-agent`, `web-app`, `cli`, `api`, `library`, `experiment`, `tool`, `game`, `mobile-app`, `extension`, `script`
  - Domain: `laravel`, `claude`, `llm`, `docker`, `automation`, `data`, `audio`, `video`, `design`
  - Status-related: `hackathon`, `tutorial`, `production`, `prototype`
- **status**: One of `active`, `complete`, `experiment`, `abandoned`, `archived`
- **cataloged**: Today's date if new entry, or preserved from existing entry if updating
- **updated**: Today's date (always set on save)

#### Step 5: Present for Approval

Display the generated entry to the user. Ask: **"Ready to save this to the catalog?"** (yes = save as-is, or the user describes what to change). Do NOT phrase the question in a way where "yes" could mean "yes, I want to make changes". Apply any requested changes before saving.

#### Step 6: Save to Catalog

**Update catalog.json:**
Read the current file, parse the JSON array, add or replace the entry (match by `path`), sort alphabetically by `name`, write back.

**Update catalog.md:**
Regenerate the full markdown file from catalog.json using this format:

```markdown
# Project Catalog

> {count} projects indexed

## project-name
**Path:** ~/path/to/project
**Tech:** python, fastapi, sqlite | **Tags:** api, experiment
**Status:** active | **Cataloged:** 2026-02-22 | **Updated:** 2026-03-05

Rich summary paragraph(s) here — as detailed as needed to understand the project.

---

## next-project-name
...
```

Sort sections alphabetically by name.

Confirm success: "Cataloged **{name}** — {total} projects in catalog."

---

### Mode 2: Search the Catalog

**Trigger**: `/project-catalog search <query>` or "search my projects for X"

#### Search Process

1. Read `~/.claude/project-catalog/catalog.json`
2. Search across all fields: name, summary, tech, tags
3. Present matching entries in a readable format
4. If no matches, suggest related tags or broader search terms

Display results as:

```
Found {n} projects matching "{query}":

**project-name** — first sentence of summary
  Tech: x, y, z | Tags: a, b, c | Status: active
  Path: ~/path/to/project-name
```

---

### Mode 3: List

**Trigger**: `/project-catalog list`

Show all cataloged projects as a compact table:

```
| Project | Tech | Status | Updated |
|---------|------|--------|---------|
| name    | x, y | active | 2026-03-05 |
```

---

### Mode 4: Stats

**Trigger**: `/project-catalog stats`

Show counts by status, top tags, top tech, total cataloged.
