# Skills

> Add custom skills here when you specialize the template.
> Skills are domain-specific knowledge that Claude can reference.

## What is a skill?

A skill is a markdown file that teaches Claude how to do something specific.
Example: email copywriting rules, code review checklist, content writing frameworks.

## How to add a skill

1. Create a folder: `skills/[skill-name]/`
2. Add `SKILL.md` inside with:

```markdown
---
name: [skill-name]
description: [What this skill does. One sentence.]
---

# [Skill Title]

[Instructions, frameworks, checklists, rules]
```

3. Reference it in `CLAUDE.md` if Claude should always know about it.

## How to add a command

Commands are quick-access shortcuts for common tasks.

1. Create a file: `skills/commands/[command-name].md`
2. Format:

```markdown
---
description: [What this command does]
argument-hint: <what the user types after the command>
---

[Step-by-step instructions for Claude to follow]
```

## Examples of skills by role

| Role | Example Skills |
|------|---------------|
| Email Marketing | email-copywriting, push-notifications, ab-testing, segmentation |
| Content Writer | seo-writing, social-media, blog-structure, headline-frameworks |
| Project Manager | sprint-planning, status-reports, stakeholder-updates, risk-assessment |
| Developer | code-review, api-design, testing-strategy, documentation |
| Sales | outreach-emails, proposal-writing, objection-handling, pipeline-reports |
