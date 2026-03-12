# Memory System

> Claude reads these files at session start and updates them after each task.

## How it works

1. At session start, Claude reads all `.md` files in this folder
2. During work, Claude refers to past learnings for context
3. After completing a task, Claude updates the relevant file
4. Next session, Claude has the accumulated knowledge

## Files

| File | What goes here |
|------|---------------|
| `learnings.md` | General lessons: what works, what doesn't, patterns discovered |
| `projects.md` | Notes per project: context, decisions, results |
| `people.md` | Preferences and notes about people you work with (clients, team) |

## Entry format

```markdown
## [DATE]
- [WHAT YOU LEARNED] — [CONTEXT/EVIDENCE]
```

## Rules for Claude

- Don't duplicate existing entries
- Update old entries when you have new data (add "Updated: [DATE]")
- Be specific: not "it went well" but concrete results with numbers
- Note WHAT worked and WHY you think it worked
- Keep entries concise — one learning per bullet
- Reverse chronological (newest first)
