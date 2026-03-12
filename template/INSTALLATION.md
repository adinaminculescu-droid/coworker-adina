# Installation & Setup — Coworker Template

> Generic template. Create specialized variants (email marketing, content, PM, dev, etc.) from this base.
> Read everything before you start.

---

## What is Claude Coworker?

Claude Cowork is a feature in the **Claude Desktop App** that turns Claude from a chatbot into an autonomous digital coworker.

| Regular Chat | Coworker |
|-------------|----------|
| Answers questions | Works on complete tasks |
| No file access | Reads/writes directly to local folders |
| No external tools | Connects to tools via MCP |
| Every conversation starts from zero | Persistent context through markdown files |
| Manual | Autonomous — plans and executes |

**Requirements:** Claude Desktop App (macOS/Windows), Plan Pro/Max/Team/Enterprise.

---

## Template Structure

```
template/
├── CLAUDE.md              ← The brain — role, rules, session start
├── TASKS.md               ← Task tracking
├── INSTALLATION.md        ← This guide
│
├── context/               ← WHO YOU ARE (rarely changes)
│   ├── about-me.md        ← Your profile
│   ├── working-style.md   ← How you work, tone, preferences
│   └── tools-stack.md     ← Your tools
│
├── knowledge/             ← WHAT YOU KNOW (business context)
│   ├── business.md        ← Company, products, metrics
│   ├── audiences.md       ← Audiences, segments
│   ├── history.md         ← Work history, results
│   └── reference/         ← Examples, inspiration, templates
│
├── work/                  ← ACTIVE WORK
│   └── _archive/          ← Old projects (never delete)
│
├── reports/               ← Generated reports
├── filedrop/              ← Inbox (drop files here)
│
├── system/                ← INTERNAL SYSTEM
│   ├── CHANGELOG.md       ← Work journal
│   ├── memory/            ← Claude's memory
│   │   ├── README.md      ← Memory instructions
│   │   ├── learnings.md   ← General lessons
│   │   ├── projects.md    ← Per-project notes
│   │   └── people.md      ← People preferences
│   └── archive/           ← Old changelogs
│
├── skills/                ← Specialized skills (you add these)
│   └── README.md          ← How to add skills
│
└── .gitignore
```

---

## Each File — Explained Simply

### `CLAUDE.md` — The Coworker's Brain

The first file read at every session start. Contains:
- What role Claude has (email specialist, PM, developer, etc.)
- What files to read at start
- What tools are connected
- Working rules
- Where to find each type of information

**Analogy:** Job description + procedures manual.
**Rule:** Under 200 lines. Reference files, don't duplicate.

### `TASKS.md` — Task List

Todo list with sections: Active, Backlog, Recurring, Waiting, Done.
Claude reads it every session and knows what needs to be done.

**Analogy:** Trello board in text.

### `context/about-me.md` — Your Profile

Name, role, company, industry, schedule, strengths, where you need Claude, preferences.

**Analogy:** Brief for a freelancer.

### `context/working-style.md` — How You Work

Tone (formal/casual), voice scale, output rules, good/bad examples, words used vs forbidden.

**Analogy:** Personal brand book.

### `context/tools-stack.md` — Your Tools

What platforms you use, what Claude can do with each, what it cannot, important IDs.

**Analogy:** Tool inventory.

### `knowledge/business.md` — Your Business

Company, products/services, pricing, metrics, competitors, seasonal calendar.

**Analogy:** Internal catalog.

### `knowledge/audiences.md` — Your Audiences

Who you serve: segments, size, goals, how to speak to each one.

### `knowledge/history.md` — Work History

Benchmarks, recent projects with results, what worked, what didn't.

**THE MOST VALUABLE FILE LONG-TERM.** The more data you add, the better Claude gets.

### `knowledge/reference/` — Reference Material

Examples, templates, competitor analysis, assets. Claude looks here for inspiration.

### `work/` — Active Work

Each project gets its own subfolder:
```
work/
├── 2026-03-11_project-name/
│   ├── CONTEXT.md        ← brief: what, for whom, goal
│   └── [deliverables]
└── _archive/             ← old projects
```

### `filedrop/` — Inbox

Drop any file here. Claude checks at session start.

### `system/memory/` — Claude's Memory

Claude writes notes for future sessions:
- `learnings.md` — general lessons
- `projects.md` — per-project notes
- `people.md` — people/client preferences

### `system/CHANGELOG.md` — Work Journal

Claude logs what it did in each session.

### `skills/` — Specialized Skills

Domain-specific knowledge you add. Empty in the template — fill when you specialize.

---

## Step-by-Step Installation

### Step 1 — Clone

```bash
git clone https://github.com/[REPO_URL].git ~/my-coworker
```

### Step 2 — Open in Claude Desktop

Claude Desktop App → File → Open Folder → select the folder.
Claude automatically reads `CLAUDE.md`.

### Step 3 — Fill in Your Data

**Required:**
1. `CLAUDE.md` — define the role (replace [ROLE_TITLE], [ROLE_DESCRIPTION])
2. `context/about-me.md` — fill in your profile
3. `context/working-style.md` — fill in your style

**Recommended:**
4. `context/tools-stack.md` — add your tools
5. `knowledge/business.md` — add business context
6. `knowledge/audiences.md` — add your audiences
7. `knowledge/history.md` — add at least 3 past projects

### Step 4 — Configure MCP Connectors (optional)

MCP connectors are NOT installed from the repo. They connect through Claude Desktop settings:

Claude Desktop → Settings → Connectors/MCP → add your tools.

Each connector requires OAuth or API key. Follow the in-app instructions.

**Claude works without MCP connectors** — it uses data from local files.

### Step 5 — First Session

Claude will:
1. Read `CLAUDE.md`
2. Read context files
3. Read memory files
4. Check `TASKS.md`
5. Check `filedrop/`
6. Ask what you want to work on

---

## Memory System

### The Problem

Claude **has no automatic memory between sessions**. Each session starts from zero.

### The Solution

Memory through **markdown files** in `system/memory/`. Claude reads at start, writes at end.

### How It Works

```
Session 1:
  → Claude works on a task
  → Notices something useful
  → Writes to system/memory/learnings.md

Session 2 (another day):
  → Claude reads system/memory/learnings.md
  → Sees previous note
  → Applies what it learned
```

### Memory Files

**`learnings.md`** — General lessons:
```markdown
## 2026-03-11
- Short-form content converts better on mobile — A/B test from project X
- Client Y prefers formal tone, no emoji
```

**`projects.md`** — Per-project notes:
```markdown
## Project Alpha — 2026-03-11
- Context: landing page redesign
- Decisions: went with minimalist layout
- Results: +22% conversion rate
- Next: A/B test headline variations
```

**`people.md`** — People preferences:
```markdown
## Client: John
- Prefers: direct tone, no jargon
- Doesn't want: long deliverables, wants bullet points
- Updated: 2026-03-11
```

---

## Multi-Project — 5 Workspaces

### How It Works

Each folder = separate project with isolated memory:

```
~/coworker-client-A/system/memory/  ← Client A memory
~/coworker-client-B/system/memory/  ← Client B memory
~/coworker-project-C/system/memory/ ← Project C memory
```

### Switching Between Projects

1. Open Client A folder → Claude reads Client A memory
2. Close session
3. Open Client B folder → Claude reads Client B memory

**Zero contamination between projects.** Isolation is natural through folder structure.

### Global Learnings (optional)

If you want shared lessons across all projects:

```
~/.claude/global-learnings.md
```

Add to each project's CLAUDE.md:
```markdown
Also read `~/.claude/global-learnings.md` for cross-project lessons.
```

---

## Advanced Memory MCPs (optional)

If markdown files aren't enough, you can add memory MCP servers.
**All are free, open-source, run locally.**

| Solution | What it does | Complexity |
|----------|-------------|------------|
| **KG MCP (official)** | Local knowledge graph, entities + relations | Easy |
| **Mem0 / OpenMemory** | Semantic search through memory | Easy |
| **Graphiti** | Temporal graph (tracks changes over time) | Medium |
| **Aegis Memory** | Enterprise multi-agent, scoping | Medium |
| **Neo4j MCP** | Professional graph database | Medium |

**Recommendation:** Start with markdown files. Add MCP only if you feel the need.

### Setup Official KG MCP (simplest)

In Claude Desktop settings:
```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"],
      "env": {
        "MEMORY_FILE_PATH": "/path/to/your/workspace/system/memory.json"
      }
    }
  }
}
```

---

## How to Create a Specialized Variant

This template is generic. To create a specialized variant:

### 1. Clone the Template

```bash
cp -r template/ ~/my-email-marketing-coworker/
```

### 2. Specialize CLAUDE.md

Change the role, rules, tools:
```markdown
# Email Marketing Specialist — Cowork Workspace
> You are an email marketing and push notification specialist.
```

### 3. Add Domain-Specific Skills

Create skills in `skills/`:
```
skills/
├── email-copywriting/SKILL.md
├── push-notifications/SKILL.md
├── ab-testing/SKILL.md
└── commands/
    ├── draft-campaign.md
    └── campaign-report.md
```

### 4. Fill in Knowledge Files

Add industry-specific context in `knowledge/`.

### 5. Add Relevant MCP Connectors

Document specific connectors in `context/tools-stack.md`.

### Variant Examples

| Variant | Role | Typical Skills | Typical MCPs |
|---------|------|---------------|-------------|
| Email Marketing | Email + push specialist | copywriting, segmentation, A/B testing | AWeber, OneSignal, Gmail |
| Content Writer | Blog + social media | SEO writing, headlines, social formats | WordPress, Buffer, Analytics |
| Project Manager | Sprint + stakeholders | status reports, planning, risk assessment | Jira, Confluence, Slack |
| Developer | Code + architecture | code review, API design, testing | GitHub, Linear, Sentry |
| Sales | Outreach + pipeline | cold emails, proposals, objection handling | HubSpot, Gmail, LinkedIn |
| Designer | UI/UX + brand | design critique, user research, accessibility | Figma, Notion |

---

## What This Template Does NOT Do

- **Does not send or publish anything.** Claude only drafts. You review.
- **Does not install MCP connectors automatically.** Connectors are configured manually in Claude Desktop.
- **Does not have automatic memory.** Memory works through markdown files.
- **Does not work on web/mobile.** Claude Desktop App only.

---

## Setup Checklist

- [ ] Template cloned
- [ ] `CLAUDE.md` — role defined
- [ ] `context/about-me.md` — filled in
- [ ] `context/working-style.md` — filled in
- [ ] `context/tools-stack.md` — filled in
- [ ] `knowledge/business.md` — filled in
- [ ] `knowledge/audiences.md` — filled in
- [ ] `knowledge/history.md` — at least 3 past projects
- [ ] MCP connectors configured (if using)
- [ ] First session tested

---

## Resources

- [Claude Cowork — Get Started](https://support.claude.com/en/articles/13345190-get-started-with-cowork)
- [Claude Cowork — Use Safely](https://support.claude.com/en/articles/13364135-use-cowork-safely)
- [Knowledge Graph MCP Server](https://github.com/modelcontextprotocol/servers)
- [Mem0 / OpenMemory MCP](https://github.com/mem0ai/mem0-mcp)
- [Graphiti Temporal Knowledge Graph](https://github.com/getzep/graphiti)
- [Aegis Memory](https://github.com/quantifylabs/aegis-memory)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)
