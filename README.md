# Claude Coworker — Template & Setup

A generic template system for building Claude Coworker workspaces. Clone the template, specialize it for any role, and get an autonomous digital coworker.

> **Full guide:** See [`template/INSTALLATION.md`](template/INSTALLATION.md) for detailed explanations of every file, the memory system, multi-project management, and advanced MCP memory options.

## Structure

```
template-coworker/
├── template/     ← The workspace template (clone this for each project)
├── setup/        ← Claude Code skills that create & configure templates
└── README.md     ← You are here
```

## Two Folders, Two Purposes

### `template/` — The Workspace Template

The actual coworker workspace that users clone and fill in. This is what becomes your working environment in Claude Desktop.

| Folder / File | What it is | How often you touch it |
|---------------|-----------|----------------------|
| `CLAUDE.md` | The brain — defines Claude's role, rules, what to read at session start, connected tools | Once during setup, rarely after |
| `TASKS.md` | Active task list — Claude reads this every session to know what to work on | Every session |
| `context/about-me.md` | Your profile — name, role, company, industry, strengths, preferences | Once, update when role changes |
| `context/working-style.md` | Your voice — tone scale (formal↔casual), output rules, words you use/avoid, examples | Once, refine over time |
| `context/tools-stack.md` | Your tools — what platforms you use, what Claude can/cannot do with each | Once, update when tools change |
| `knowledge/business.md` | Your business — company, products, pricing, metrics, competitors, seasonal calendar | Update quarterly |
| `knowledge/audiences.md` | Your audiences — who you serve, segments, goals, how to speak to each | Update as segments change |
| `knowledge/history.md` | Work history — past projects with results, benchmarks, what worked/failed. **Gets more valuable over time.** | After every major project |
| `knowledge/reference/` | Reference material — examples, competitor work, templates, assets Claude uses for inspiration | Drop files anytime |
| `work/` | Active projects — each project gets a subfolder with a CONTEXT.md brief | Every session |
| `filedrop/` | Inbox — drop any file here, Claude checks it at session start | Anytime |
| `reports/` | Generated reports and deliverables Claude produces | Claude writes here |
| `system/memory/` | Claude's memory — learnings, per-project notes, people preferences. Read at start, updated after each task. | Claude manages this |
| `system/CHANGELOG.md` | Work journal — Claude logs what it did in each session | Claude manages this |
| `skills/` | Domain-specific skills — frameworks, checklists, templates added during specialization | During specialization |
| `INSTALLATION.md` | Full setup guide with detailed explanations of every file | Read once |

**How to use:** Copy the `template/` folder, rename it, fill in the `[PLACEHOLDER]` values, open in Claude Desktop.

### `setup/` — The Setup Toolkit

A Claude Code project with skills that automate creating and configuring workspaces. Instead of manually copying and editing files, these skills walk you through it interactively.

| Skill | What it does | When to use |
|-------|-------------|------------|
| `/setup-coworker` | Creates the full folder structure + all template files from scratch | First time — starting a new workspace |
| `/specialize-coworker` | Fills in CLAUDE.md with role-specific content, creates 3-5 domain skills, adapts context files | After setup — adapting for your role |
| `/add-coworker-context` | Asks you questions and fills in about-me, working-style, or tools-stack interactively | After specialization — adding your profile |
| `/add-coworker-skill` | Creates a new domain skill (framework, checklist, template, or reference) with proper structure | Anytime — adding expertise |

**How to use:** Open the `setup/` folder in Claude Code. The skills become available as slash commands.

## Quick Start

### Option A — Manual (just the template)

```bash
cp -r template/ ~/my-coworker/
# Open ~/my-coworker/ in Claude Desktop App
# Fill in [PLACEHOLDER] values in CLAUDE.md and context/ files
```

### Option B — Automated (with setup skills)

```bash
# 1. Open setup/ folder in Claude Code
# 2. Run: /setup-coworker ~/my-coworker
# 3. Run: /specialize-coworker email-marketing
# 4. Run: /add-coworker-context
# 5. Open ~/my-coworker/ in Claude Desktop App — your coworker is ready
```

## Built-in Role Presets

`/specialize-coworker` includes ready-made configurations for:

| Role | What Claude becomes | Typical tools |
|------|-------------------|--------------|
| **Email Marketing** | Email + push notification specialist | AWeber, OneSignal, Gmail |
| **Content Writer** | Blog + social media strategist | WordPress, Buffer, Analytics |
| **Project Manager** | Sprint planner + stakeholder coordinator | Jira, Confluence, Slack |
| **Developer** | Senior dev + technical advisor | GitHub, Linear, Sentry |
| **Sales** | Outreach + pipeline specialist | HubSpot, Gmail, LinkedIn |

You can also create custom roles — the presets are just starting points.

## Memory System

Claude has **no automatic memory between sessions**. This template solves that with markdown files:

- `system/memory/learnings.md` — General lessons Claude learned (what worked, what didn't)
- `system/memory/projects.md` — Per-project notes (context, decisions, results)
- `system/memory/people.md` — People preferences (tone, format, what they like/dislike)

Claude reads these at session start and updates them after each task. Over time, Claude gets better because it remembers what worked.

**Multi-project:** Each workspace folder has its own isolated memory. 5 projects = 5 separate memory stores. Zero contamination between them.

## Requirements

- **Claude Desktop App** (macOS or Windows)
- **Claude Plan:** Pro, Max, Team, or Enterprise
- **MCP connectors** configured in Claude Desktop settings (optional — Claude works without them)

## What This Does NOT Do

- **Does not send or publish anything** — Claude only drafts, you review first
- **Does not install MCP connectors** — connectors are configured manually in Claude Desktop settings
- **Does not have automatic memory** — memory works through markdown files that Claude reads/writes
- **Does not work on web or mobile** — requires the Claude Desktop App

## Resources

- [Claude Cowork — Get Started](https://support.claude.com/en/articles/13345190-get-started-with-cowork)
- [Claude Cowork — Use Safely](https://support.claude.com/en/articles/13364135-use-cowork-safely)
- [Knowledge Graph MCP Server](https://github.com/modelcontextprotocol/servers)
- [Mem0 / OpenMemory MCP](https://github.com/mem0ai/mem0-mcp)
