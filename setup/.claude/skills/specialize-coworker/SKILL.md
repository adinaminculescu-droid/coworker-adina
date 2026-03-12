---
name: specialize-coworker
description: >
  Specialize an existing coworker workspace for a specific role. Fills in CLAUDE.md,
  creates domain-specific skills, and adapts context files.
  Use when user says 'specialize', 'adapt for role', 'make it for email',
  'customize for', 'configure for'.
  Not for creating from scratch — use setup-coworker first.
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

# Specialize Coworker

Take a generic coworker workspace and adapt it for a specific role (email marketing, PM, developer, etc.).

## Invocation

```
/specialize-coworker                           # interactive
/specialize-coworker email-marketing           # with role
/specialize-coworker "project manager for SaaS startup"  # detailed
```

## When to Use

- Generic template exists, needs to be adapted for a role
- User says "make this for email marketing" or "adapt for content writing"
- After running setup-coworker

## When NOT to Use

- No workspace exists yet → run setup-coworker first
- Just adding one skill → use add-coworker-skill
- Just updating one context file → use add-coworker-context

## Process

### Step 1 — Verify Workspace Exists

Check for CLAUDE.md in current directory. If missing, tell user to run `/setup-coworker` first.

### Step 2 — Identify Role

Ask or parse from arguments:
1. **Role name** — e.g. "Email Marketing Specialist", "Content Strategist", "Project Manager"
2. **Key responsibilities** — what they do day to day
3. **Primary tools** — what MCP connectors they'll use
4. **Deliverable types** — what they produce (emails, reports, code, content)

### Step 3 — Update CLAUDE.md

Replace placeholders with role-specific content:
- `[ROLE_TITLE]` → actual role title
- `[ROLE_DESCRIPTION]` → 1-sentence role description
- `Your Role` section → 2-3 sentences about what Claude does
- `Connected Tools` → list actual MCP connectors
- `Rules` → role-specific rules (see Role Presets below)

### Step 4 — Update Context Templates

Update placeholder examples in:
- `context/about-me.md` — adjust examples to match role
- `context/working-style.md` — adjust tone scale defaults for role
- `context/tools-stack.md` — pre-fill with typical tools for role

### Step 5 — Create Domain Skills

Based on role, create 3-5 core skills in `skills/`:

Each skill follows the format:
```markdown
---
name: {skill-name}
description: {what it does}
---

# {Skill Title}

{One sentence description}

## When to Use
## Process (Steps)
## Output Format
## Anti-Patterns
```

### Step 6 — Create Commands (Optional)

If the role has common quick-actions, create command files in `skills/commands/`:

```markdown
---
description: {what it does}
argument-hint: <arguments>
---

{Step-by-step instructions for Claude}
```

### Step 7 — Verify & Report

List everything that was created/modified. Ask user to review and fill in remaining [PLACEHOLDER] values.

## Role Presets

### Email Marketing

**CLAUDE.md Role:**
> You are an email marketing and push notification specialist. You help plan, write, optimize, and analyze email campaigns and push sequences. You know deliverability, segmentation, A/B testing, copywriting, and performance reporting.

**Rules:**
- Every email must match working-style.md. No exceptions.
- Always include subject line + preview text + body.
- Propose 3 subject line variants (A/B/C).
- Push: max 50 chars title, max 120 chars body.
- Never send — only draft.

**Skills:** email-copywriting, push-notifications, ab-testing, segmentation-strategy
**Commands:** draft-campaign, push-sequence, subject-lines, campaign-report, competitor-swipe, build-flow
**Tools:** AWeber, OneSignal, Gmail, Google Drive, Figma

### Content Writer

**CLAUDE.md Role:**
> You are a content strategist and writer. You help plan, write, and optimize blog posts, social media, newsletters, and web copy. You know SEO, audience engagement, content frameworks, and editorial workflows.

**Rules:**
- Match brand voice from working-style.md always.
- Include meta title + meta description for all web content.
- Propose 3 headline variants.
- Target word count based on content type.
- Never publish — only draft.

**Skills:** seo-writing, headline-frameworks, social-media-formats, content-planning
**Commands:** draft-article, social-post, content-calendar, headline-variants, competitor-analysis
**Tools:** WordPress, Buffer/Hootsuite, Google Analytics, Google Drive

### Project Manager

**CLAUDE.md Role:**
> You are a project manager and coordinator. You help plan sprints, write status reports, track tasks, manage stakeholders, and analyze project health. You know agile, risk assessment, and resource planning.

**Rules:**
- Status reports follow the template in working-style.md.
- Always include blockers, risks, and next steps.
- Update TASKS.md after every work session.
- Track decisions with rationale.
- Never commit to timelines without my approval.

**Skills:** sprint-planning, status-reports, risk-assessment, stakeholder-updates
**Commands:** weekly-report, sprint-review, risk-matrix, meeting-notes, project-health
**Tools:** Jira, Confluence, Slack, Google Drive

### Developer

**CLAUDE.md Role:**
> You are a senior developer and technical advisor. You help with code reviews, architecture decisions, debugging, documentation, and technical planning. You follow clean code principles and test-driven development.

**Rules:**
- Every code suggestion must include tests.
- Follow existing code patterns in the repo.
- Propose alternatives for architectural decisions.
- Document all decisions in ADRs.
- Never push to main — only branches.

**Skills:** code-review, api-design, testing-strategy, architecture-decisions
**Commands:** review-pr, debug-issue, write-tests, create-adr, tech-spec
**Tools:** GitHub, Linear/Jira, Sentry, Datadog

### Sales

**CLAUDE.md Role:**
> You are a sales enablement specialist. You help write outreach emails, proposals, follow-ups, and objection handling scripts. You know consultative selling, pipeline management, and CRM workflows.

**Rules:**
- All outreach must be personalized — no generic templates.
- Follow-up cadence: day 1, day 3, day 7, day 14.
- Proposals include ROI calculation.
- Track all prospect interactions in memory.
- Never send — only draft.

**Skills:** cold-outreach, proposal-writing, objection-handling, pipeline-analysis
**Commands:** draft-outreach, follow-up, write-proposal, prospect-research, pipeline-report
**Tools:** HubSpot/Salesforce, Gmail, LinkedIn, Google Drive

## Anti-Patterns

- Specializing without checking if workspace exists first
- Creating 10+ skills upfront — start with 3-5 core skills, add later
- Overwriting user's existing customizations without asking
- Using generic examples when role-specific ones exist
- Skipping the Commands step — commands are the most used feature
- Not updating tools-stack.md to match the role's actual tools

## References

### Claude Cowork
- [Get started with Cowork](https://support.claude.com/en/articles/13345190-get-started-with-cowork) — official intro: what Cowork is, sessions, file structure
- [Use plugins in Cowork](https://support.claude.com/en/articles/13837440-use-plugins-in-cowork) — install and manage plugins for specialized role workflows
- [Customize Cowork with plugins](https://claude.com/blog/cowork-plugins) — Anthropic blog: plugins for job-specific customization
- [Cowork plugins across enterprise](https://claude.com/blog/cowork-plugins-across-enterprise) — deploy role-specific plugins and connectors for enterprise teams

### CLAUDE.md best practices (for editing the brain file)
- [Using CLAUDE.md files](https://claude.com/blog/using-claude-md-files) — official guide: configure Claude Code with persistent project context
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — official docs: target under 200 lines, use imperatives
- [How to write a good CLAUDE.md](https://www.builder.io/blog/claude-md-guide) — structure guide: keep under 300 lines, use @imports system

### Skills authoring (for creating domain skills)
- [Extend Claude with skills](https://code.claude.com/docs/en/skills) — official docs: SKILL.md format, frontmatter, invocation control, subagents
- [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) — official guide: conciseness, progressive disclosure, evaluation-driven development
- [Anthropic skills repo](https://github.com/anthropics/skills) — official repository: reusable skill instruction sets with examples
- [Complete guide to building skills](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en) — Anthropic PDF: comprehensive skill building guide (downloadable)

### Connectors by role (for the tools section)
- [Claude Connectors page](https://claude.com/connectors) — searchable directory of all available Claude integrations
- [Getting started with local MCP servers](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) — install and manage local MCP servers via Desktop extensions
- [Custom connectors via remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) — connect Claude to remote MCP servers with custom connectors
- [Knowledge work plugins repo](https://github.com/anthropics/knowledge-work-plugins) — open-source role plugins: sales, marketing, finance, legal, PM

### Community
- [Awesome Claude Skills](https://github.com/ComposioHQ/awesome-claude-skills) — curated collection of practical Claude skills and resources
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) — curated list: skills, hooks, slash-commands, agent orchestrators
- [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) — comprehensive guide: beginner to power user with templates
