---
name: add-coworker-skill
description: >
  Add a domain-specific skill to an existing coworker workspace.
  Creates a SKILL.md with proper structure, frameworks, and anti-patterns.
  Use when user says 'add skill', 'new skill', 'create skill for coworker',
  'add expertise'.
  Not for creating the workspace — use setup-coworker for that.
  Not for Claude Code skills — this creates coworker workspace skills.
user-invocable: true
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - WebSearch
---

# Add Coworker Skill

Create a domain-specific skill for a coworker workspace. Skills teach Claude HOW to do something in the context of this workspace.

## Invocation

```
/add-coworker-skill                              # interactive
/add-coworker-skill email-copywriting            # with name
/add-coworker-skill "SEO writing for blog posts" # with description
```

## When to Use

- Adding domain expertise to a coworker workspace
- User needs Claude to follow specific frameworks or checklists
- Workspace is set up but needs specialized knowledge

## When NOT to Use

- No workspace exists → run setup-coworker first
- Creating a Claude Code skill → use create-skill (Dragoon)
- Simple one-off instruction → just tell Claude directly

## Skill Types

1. **Framework** — teaches a methodology (e.g., email copywriting frameworks, sprint planning)
2. **Checklist** — quality gates before delivering (e.g., deliverability checklist, code review)
3. **Template** — output format for deliverables (e.g., report structure, proposal format)
4. **Reference** — domain knowledge Claude should know (e.g., industry benchmarks, regulations)

## Process

### Step 1 — Gather Info

Ask the user:
1. **What skill?** Name and one-line description
2. **What type?** Framework / Checklist / Template / Reference
3. **What problem does it solve?** When should Claude use this?
4. **Key content?** Frameworks, rules, checklists, or examples the user wants included

If user provides a detailed description, extract the answers. Don't re-ask what's obvious.

### Step 2 — Research (if needed)

If the skill requires domain expertise:
- Search web for best practices
- Read existing files in `knowledge/` for context
- Check `knowledge/reference/` for related material

### Step 3 — Create Skill File

Create `skills/{skill-name}/SKILL.md` with this structure:

```markdown
---
name: {skill-name}
description: {One sentence: what this skill does. When to use it.}
---

# {Skill Title}

{One sentence: what this skill teaches Claude.}

## When to Use

- {Situation 1}
- {Situation 2}

## When NOT to Use

- {Anti-situation 1}

## [Framework / Checklist / Template / Reference content]

{The actual skill content — frameworks, steps, rules, examples}

## Output Format

{How Claude should structure deliverables when using this skill}

## Anti-Patterns

- {Thing NOT to do 1}
- {Thing NOT to do 2}
- {Thing NOT to do 3}
```

### Step 4 — Create Command (optional)

If the skill has a common invocation, create `skills/commands/{command-name}.md`:

```markdown
---
description: {What this command does}
argument-hint: <what the user types>
---

{Step-by-step process for Claude when this command is invoked}
```

### Step 5 — Update References

- Add skill to `skills/README.md` skill list
- If skill should always be loaded, add reference in `CLAUDE.md`

### Step 6 — Verify

Read back the skill file. Ask user: "Does this capture what you need? Anything to add?"

## Example Skills by Domain

### Email Marketing
- **email-copywriting**: Subject line frameworks, body structure, deliverability checklist
- **push-notifications**: Character limits, escalation patterns, quiet hours
- **ab-testing**: Test design, sample sizes, result interpretation
- **segmentation**: Lifecycle stages, behavior targeting, suppression rules

### Content
- **seo-writing**: Keyword integration, meta tags, header structure, readability
- **headline-frameworks**: Curiosity, benefit, number, question frameworks
- **social-formats**: Platform-specific formats, character limits, hashtag strategy

### Project Management
- **sprint-planning**: Story points, velocity, sprint goals, capacity
- **status-reports**: Executive summary, blockers, risks, next steps format
- **risk-assessment**: Impact/probability matrix, mitigation strategies

### Development
- **code-review**: Security, performance, readability, test coverage checks
- **api-design**: REST conventions, versioning, error handling, documentation
- **testing-strategy**: Unit/integration/e2e, coverage targets, edge cases

## Anti-Patterns

- Creating skills that are too generic ("write good content") — be specific
- Skills over 300 lines — split into multiple skills
- Duplicating content that belongs in knowledge/ files
- Creating skills for one-time tasks — skills are for repeated workflows
- Missing the "When NOT to Use" section — prevents misuse
- No output format — Claude won't know how to structure deliverables
- No anti-patterns — every skill should teach what NOT to do

## References

### Skills authoring (SKILL.md format and best practices)
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) — official docs: SKILL.md format, frontmatter, invocation control, subagents
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) — official guide: conciseness, progressive disclosure, evaluation-driven development
- [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — architecture: progressive disclosure, three loading levels, skill types
- [Complete guide to building skills](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en) — Anthropic PDF: comprehensive skill building guide (downloadable)
- [Equipping agents with skills](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills) — Anthropic blog: modular composable skill packages for AI agents
- [Anthropic skills repo](https://github.com/anthropics/skills) — official repository: reusable skill instruction sets with examples
- [Skill creator SKILL.md](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) — Anthropic's own skill-creator with agents, assets, evaluation scripts

### CLAUDE.md best practices (context for skills that modify it)
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — official docs: target under 200 lines, use imperatives
- [Using CLAUDE.md files](https://claude.com/blog/using-claude-md-files) — official guide: configure Claude Code with persistent project context

### Community skill examples (for research step)
- [Awesome Claude Skills](https://github.com/ComposioHQ/awesome-claude-skills) — curated collection of practical Claude skills and resources
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) — curated list: skills, hooks, slash-commands, agent orchestrators
- [Awesome Claude Code Toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) — comprehensive toolkit: 135 agents, 35 skills, 7 templates
- [Claude Code Skills Guide](https://vertu.com/lifestyle/claude-code-skills-the-complete-guide-to-automating-your-development-workflow/) — practical guide: automate dev workflows with SKILL.md files
