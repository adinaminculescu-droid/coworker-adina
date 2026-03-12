---
name: setup-coworker
description: >
  Scaffold a complete Claude Coworker workspace from scratch. Creates folder structure,
  CLAUDE.md, context files, knowledge files, memory system, and task tracking.
  Use when user says 'setup coworker', 'create workspace', 'new coworker',
  'scaffold coworker', 'init coworker', 'new project workspace'.
  Not for specializing an existing workspace — use specialize-coworker instead.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
---

# Setup Coworker

Create a complete Claude Coworker workspace with all folders, template files, and memory system.

## Invocation

```
/setup-coworker                          # interactive — asks for path
/setup-coworker ~/my-coworker            # with target path
/setup-coworker . email-marketing        # current dir + role hint
```

## When to Use

- Starting a brand new coworker workspace from scratch
- User wants a fresh template for a new project/client
- First-time setup

## When NOT to Use

- Workspace already exists → use `specialize-coworker` instead
- Adding a single file → use `add-coworker-context` or `add-coworker-skill`
- User already has a CLAUDE.md and just wants to improve it

## Process

### Step 1 — Gather Info

Ask the user (skip if already provided):

1. **Where?** Target path (default: current directory)
2. **What role?** (optional — can specialize later)
   - Examples: email marketing, content writer, project manager, developer, sales
   - If no role: create generic template
3. **What tools?** (optional — MCP connectors they'll use)

### Step 2 — Create Folder Structure

```bash
mkdir -p {target}/context
mkdir -p {target}/knowledge/reference
mkdir -p {target}/work/_archive
mkdir -p {target}/reports
mkdir -p {target}/filedrop
mkdir -p {target}/system/memory
mkdir -p {target}/system/archive
mkdir -p {target}/skills
```

Add `.gitkeep` to empty folders: `work/_archive`, `reports`, `filedrop`, `system/archive`, `knowledge/reference`.

### Step 3 — Create Core Files

Create these files using the templates below:

1. `CLAUDE.md` — main instruction file (use template-claude-md)
2. `TASKS.md` — task tracking
3. `.gitignore` — exclude memory, filedrop contents, OS files

### Step 4 — Create Context Files

1. `context/about-me.md` — user profile with placeholders
2. `context/working-style.md` — tone, preferences, output rules
3. `context/tools-stack.md` — tools and platforms

### Step 5 — Create Knowledge Files

1. `knowledge/business.md` — company, products, metrics
2. `knowledge/audiences.md` — who they serve
3. `knowledge/history.md` — past work and results
4. `knowledge/reference/README.md` — explain what goes here

### Step 6 — Create Memory System

1. `system/memory/README.md` — how memory works, rules for Claude
2. `system/memory/learnings.md` — general lessons (starts empty)
3. `system/memory/projects.md` — per-project notes (starts empty)
4. `system/memory/people.md` — people preferences (starts empty)
5. `system/CHANGELOG.md` — work log template

### Step 7 — Create Skills Placeholder

1. `skills/README.md` — how to add skills, examples by role

### Step 8 — Verify

Check that ALL files exist:
- [ ] CLAUDE.md
- [ ] TASKS.md
- [ ] .gitignore
- [ ] context/about-me.md
- [ ] context/working-style.md
- [ ] context/tools-stack.md
- [ ] knowledge/business.md
- [ ] knowledge/audiences.md
- [ ] knowledge/history.md
- [ ] knowledge/reference/README.md
- [ ] system/memory/README.md
- [ ] system/memory/learnings.md
- [ ] system/memory/projects.md
- [ ] system/memory/people.md
- [ ] system/CHANGELOG.md
- [ ] skills/README.md

Report: "Workspace created at {target}. Next: run `/specialize-coworker` to adapt for your role, or fill in the [PLACEHOLDER] fields manually."

## CLAUDE.md Template

```markdown
# [ROLE_TITLE] — Cowork Workspace

> You are a [ROLE_DESCRIPTION].
> Read this file at the start of every session.

## Your Role

[DESCRIBE what Claude does. 2-3 sentences max.]

## Who I Am

Read `context/about-me.md`

## How I Work

Read `context/working-style.md` — follow these preferences for all output.

## My Tools

Read `context/tools-stack.md` — the tools and platforms I use.

## Where to Find Things

| What | Where |
|------|-------|
| My profile | `context/about-me.md` |
| Working style | `context/working-style.md` |
| Tools & platforms | `context/tools-stack.md` |
| Business context | `knowledge/business.md` |
| Audiences | `knowledge/audiences.md` |
| Past work | `knowledge/history.md` |
| Reference material | `knowledge/reference/` |
| Active tasks | `TASKS.md` |
| Current work | `work/` |
| Reports | `reports/` |
| Inbox | `filedrop/` |
| Memory | `system/memory/` |
| Change log | `system/CHANGELOG.md` |

## Session Start

1. Read this file
2. Read `context/about-me.md` and `context/working-style.md`
3. Read `system/memory/learnings.md`
4. Check `TASKS.md`
5. Check `filedrop/` for new files
6. Ask me what I want to work on

## Connected Tools

- **[TOOL_1]** — [WHAT_IT_DOES]
- **[TOOL_2]** — [WHAT_IT_DOES]

If a connector fails, fall back to `filedrop/` and ask me to export data.

## Memory System

At session start: read all files in `system/memory/`.
After each task: update the relevant memory file.

Format: `- [DATE] [LEARNING] — [CONTEXT/EVIDENCE]`

Rules:
- Don't duplicate entries
- Update old entries with new data (add "Updated: [DATE]")
- Be specific with numbers and results
- Note WHAT worked and WHY

## Rules

- [RULE_1 — customize for your role]
- [RULE_2]
- [RULE_3]
- Create `CONTEXT.md` in every new folder inside `work/`.
- Log all work in `system/CHANGELOG.md`.
- Never delete — archive to `_archive/`.
```

## Anti-Patterns

- Creating workspace inside an existing workspace (check for CLAUDE.md first)
- Skipping memory system files — they're essential for cross-session learning
- Creating too many folders upfront — start simple, add as needed
- Putting real data in template files — keep [PLACEHOLDER] format
- Forgetting .gitkeep in empty folders — they won't survive git commit
- Creating skills during setup — use specialize-coworker or add-coworker-skill after

## References

### Claude Cowork (what we're building for)
- [Get started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-cowork) — official intro: what Cowork is, sessions, file structure
- [Use Cowork safely](https://support.claude.com/en/articles/13364135-use-cowork-safely) — safety rules, permissions, what not to store
- [Schedule recurring tasks in Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork) — set up automated recurring tasks with cron scheduling
- [Use plugins in Cowork](https://support.claude.com/en/articles/13837440-use-plugins-in-cowork) — install and manage plugins for specialized workflows
- [Cowork plugins across enterprise](https://claude.com/blog/cowork-plugins-across-enterprise) — deploy role-specific plugins and connectors for enterprise teams

### CLAUDE.md best practices (the brain file)
- [Using CLAUDE.md files](https://claude.com/blog/using-claude-md-files) — official guide: configure Claude Code with persistent project context
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — official docs: target under 200 lines, use imperatives
- [How to write a good CLAUDE.md](https://www.builder.io/blog/claude-md-guide) — structure guide: keep under 300 lines, use @imports system
- [Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) — cover WHAT, WHY, HOW; keep under 150-200 instructions

### Memory system (cross-session persistence)
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) — official docs: CLAUDE.md files, auto memory, /memory command
- [The CLAUDE.md memory system](https://institute.sfeir.com/en/claude-code/claude-code-memory-system-claude-md/) — deep dive: four memory levels, auto memory, team workflows
- [Knowledge Graph MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) — official MCP server: persistent knowledge graph with entities/relations
- [Mem0 / OpenMemory MCP](https://github.com/mem0ai/mem0-mcp) — semantic memory API wrapper for long-term AI storage

### MCP connectors (tools setup)
- [Getting started with local MCP servers](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) — install and manage local MCP servers via Desktop extensions
- [Custom connectors via remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) — connect Claude to remote MCP servers with custom connectors
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp) — full MCP guide: install, auth, scopes, managed configuration
- [Claude Connectors page](https://claude.com/connectors) — searchable directory of all available Claude integrations

### Community resources
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) — curated list: skills, hooks, slash-commands, agent orchestrators
- [Awesome Claude Code Toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) — comprehensive toolkit: 135 agents, 35 skills, 7 templates
- [Claude Agent Blueprints](https://github.com/danielrosehill/Claude-Agent-Blueprints) — pre-configured agent workspace blueprints organized by use case
