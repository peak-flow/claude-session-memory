# claude-session-memory

Three Claude Code plugins for persistent session memory, project cataloging, and smart session naming.

## Plugins

### session-memory

Save session context and consolidate project knowledge across conversations.

| Command | What it does |
|---------|-------------|
| `/snap-checkpoint` | Save detailed session context (git state, files changed, decisions, next steps) to a checkpoint file |
| `/ai-brain` | Consolidate all checkpoint files into a single `ai-brain.md` knowledge file |
| `/ai-brain read` | Read project knowledge without modifying anything |

**Workflow:** Run `/snap-checkpoint` at the end of each session. Run `/ai-brain` weekly to consolidate.

### ai-name-session

AI-generated descriptive names for Claude Code conversations.

| Command | What it does |
|---------|-------------|
| `/ai-name-session` | Analyze session transcript and suggest 5 descriptive kebab-case names |

Pick a number, then run the `/rename` command it gives you. Turns random session UUIDs into scannable names like `fix-auth-middleware-token-leak`.

### project-catalog

Maintain a searchable catalog of your project folders.

| Command | What it does |
|---------|-------------|
| `/project-catalog` | Catalog the current directory (or a target folder) |
| `/project-catalog search <query>` | Search across all cataloged projects |
| `/project-catalog list` | Show all projects as a compact table |
| `/project-catalog stats` | Show counts by status, tags, and tech |

Catalog is stored at `~/.claude/project-catalog/` as both JSON and Markdown.

## Installation

Install all three plugins:

```
/install-plugin dabraham/claude-session-memory path=plugins/session-memory
/install-plugin dabraham/claude-session-memory path=plugins/ai-name-session
/install-plugin dabraham/claude-session-memory path=plugins/project-catalog
```

Or install individually — each plugin in `plugins/` is self-contained.

## File Structure

```
claude-session-memory/
├── plugins/
│   ├── session-memory/           # /snap-checkpoint + /ai-brain
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── skills/
│   │   │   └── ai-brain/
│   │   │       └── SKILL.md
│   │   └── commands/
│   │       └── snap-checkpoint.md
│   ├── ai-name-session/          # /ai-name-session
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       └── ai-name-session/
│   │           └── SKILL.md
│   └── project-catalog/          # /project-catalog
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── project-catalog/
│               └── SKILL.md
└── README.md
```

## License

MIT
