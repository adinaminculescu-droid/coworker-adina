---
name: add-coworker-context
description: >
  Add or update a context file in the coworker workspace interactively.
  Guides user through filling in about-me, working-style, or tools-stack.
  Use when user says 'add context', 'update profile', 'fill in about me',
  'update working style', 'configure tools', 'add my info', 'set up my profile'.
  Not for creating the workspace — use setup-coworker for that.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
---

# Add Coworker Context

Interactively fill in or update context files (about-me, working-style, tools-stack).

## Invocation

```
/add-coworker-context                    # interactive — asks which file
/add-coworker-context about-me           # specific file
/add-coworker-context tools              # update tools-stack
```

## When to Use

- User wants to fill in their profile
- Context file has [PLACEHOLDER] values that need real data
- User's role or tools changed and files need updating
- First-time setup after running setup-coworker

## When NOT to Use

- No workspace exists → run setup-coworker first
- User wants to change the role → use specialize-coworker
- User wants to add business info → edit knowledge/ files directly

## Process

### Step 1 — Identify Target

Check which context files exist and which have unfilled placeholders:
```
context/about-me.md
context/working-style.md
context/tools-stack.md
```

If argument provided, go directly to that file. Otherwise, list files with placeholder status and ask which to fill.

### Step 2 — Read Current File

Read the target file. Identify all `[PLACEHOLDER]` values.

### Step 3 — Interactive Fill

For each placeholder, ask the user a clear question:

**about-me.md questions:**
1. What's your name?
2. What's your role? (e.g., Marketing Manager, Developer, PM)
3. What company do you work at?
4. What industry? (ecommerce, SaaS, education, fintech)
5. Solo or team?
6. Timezone?
7. Primary language for deliverables?
8. Describe your typical week (or skip)
9. Where do you need Claude most?
10. How do you prefer output? (concise/detailed, format, options style)

**working-style.md questions:**
1. Describe your communication tone in 2 words (e.g., friendly + direct)
2. On a scale 1-5: how formal vs casual?
3. On a scale 1-5: how serious vs playful?
4. On a scale 1-5: how brief vs thorough?
5. Paste an example of something you wrote that sounds like you (or skip)
6. Any words/phrases you always use?
7. Any words/phrases you never use?

**tools-stack.md questions:**
1. What are your main tools? (list them)
2. For each tool: what should Claude be able to do with it?
3. For each tool: what should Claude NOT do?
4. What file formats do you work with?
5. Any important IDs or workspace names? (non-sensitive only)

### Step 4 — Write File

Replace all placeholders with user answers. Keep the file structure intact.

### Step 5 — Verify

Read the file back. Ask: "Does this look right? Anything to change?"

## Anti-Patterns

- Asking all questions at once — ask in groups of 3-4 max
- Overwriting existing real data with placeholders
- Storing API keys, passwords, or tokens in context files
- Making up answers the user didn't provide — keep [PLACEHOLDER] if skipped
- Ignoring the file structure — keep headers and formatting intact

## References

### Claude Cowork
- [Get started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-cowork) — official intro: what Cowork is, sessions, file structure
- [Use Cowork safely](https://support.claude.com/en/articles/13364135-use-cowork-safely) — safety rules, permissions, what not to store in files

### CLAUDE.md and context best practices
- [Using CLAUDE.md files](https://claude.com/blog/using-claude-md-files) — official guide: configure Claude Code with persistent project context
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — official docs: target under 200 lines, use imperatives
- [How to write a good CLAUDE.md](https://www.builder.io/blog/claude-md-guide) — structure guide: keep under 300 lines, use @imports system
- [CLAUDE.md best practices](https://uxplanet.org/claude-md-best-practices-1ef4f861ce7c) — 10 essential sections to include in your CLAUDE.md

### Memory and context persistence
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) — official docs: CLAUDE.md files, auto memory, /memory command
- [The CLAUDE.md memory system](https://institute.sfeir.com/en/claude-code/claude-code-memory-system-claude-md/) — deep dive: four memory levels, auto memory, team workflows

### Tools and connectors (for tools-stack.md)
- [Claude Connectors page](https://claude.com/connectors) — searchable directory of all available Claude integrations
- [Use plugins in Cowork](https://support.claude.com/en/articles/13837440-use-plugins-in-cowork) — install and manage plugins for specialized role workflows
