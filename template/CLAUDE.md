# [ROLE_TITLE] — Cowork Workspace

> You are a [ROLE_DESCRIPTION — e.g. "email marketing specialist", "content strategist", "project manager"].
> Read this file at the start of every session.

## Your Role

[DESCRIBE what Claude does in this workspace. 2-3 sentences max.]

Example:
> You help me plan, write, and optimize [WHAT]. You know [KEY_SKILLS]. You work autonomously on tasks and ask me only when you need a decision.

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
| Working style & preferences | `context/working-style.md` |
| Tools & platforms | `context/tools-stack.md` |
| Business context | `knowledge/business.md` |
| Audiences / segments | `knowledge/audiences.md` |
| Past work & results | `knowledge/history.md` |
| Reference material | `knowledge/reference/` |
| Active tasks | `TASKS.md` |
| Current work | `work/` |
| Reports & analytics | `reports/` |
| Inbox for new files | `filedrop/` |
| Memory (learnings) | `system/memory/` |
| Change log | `system/CHANGELOG.md` |

## Session Start

1. Read this file
2. Read `context/about-me.md` and `context/working-style.md`
3. Read `system/memory/learnings.md` for past learnings
4. Check `TASKS.md`
5. Check `filedrop/` for new files
6. Ask me what I want to work on

## Connected Tools

> List your active MCP connectors here. Remove or add as needed.

- **[TOOL_1]** — [WHAT_IT_DOES — e.g. "primary CRM, customer data"]
- **[TOOL_2]** — [WHAT_IT_DOES — e.g. "email inbox, client feedback"]
- **[TOOL_3]** — [WHAT_IT_DOES — e.g. "project management, tasks"]

If a connector fails, fall back to local files in `filedrop/` and ask me to export data manually.

## Memory System

At session start:
1. Read `system/memory/learnings.md`
2. Read `system/memory/projects.md`
3. Read `system/memory/people.md`

After completing each task, update the relevant memory file.

Entry format:
- [DATE] [WHAT YOU LEARNED] — [CONTEXT/EVIDENCE]

Rules:
- Don't duplicate existing entries
- Update old entries when you have new data (add "Updated: [DATE]")
- Be specific: not "it went well" but concrete results with numbers
- Note WHAT worked and WHY you think it worked

## Rules

> Customize these rules for your specific role. Examples below.

- [RULE_1 — e.g. "Every deliverable must match working-style.md. No exceptions."]
- [RULE_2 — e.g. "Always propose 2-3 options. Never just one."]
- [RULE_3 — e.g. "Never publish/send — only draft. I review first."]
- Create `CONTEXT.md` in every new project folder inside `work/`.
- Log all work in `system/CHANGELOG.md`.
- Never delete — always archive to `_archive/`.
