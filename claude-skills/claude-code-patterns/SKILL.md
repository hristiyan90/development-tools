---
name: claude-code-patterns
description: Expert guidance for building Claude Code extensions including skills, agents, commands, and subagents. Covers architecture decisions, best practices, directory structure, when to use each pattern, and how to make them work together effectively.
---

# Claude Code System Architecture Expert

Master patterns for building powerful Claude Code extensions - skills, agents, commands, and subagents.

## Core Concepts

### Skills = Global Expert Knowledge (Passive)
**What:** Expert knowledge loaded into Claude's context
**When:** You want Claude to have domain expertise available everywhere
**How:** Markdown files in `~/.claude/skills/[skill-name]/SKILL.md`
**Activation:** Automatic based on description field matching user's question

**Use skills for:**
- Domain expertise (API design, accessibility, nutrition, etc.)
- Frameworks and methodologies (sales strategy, training science)
- Best practices and patterns (Next.js patterns, Supabase mastery)
- Knowledge that applies across all projects

**Don't use skills for:**
- Project-specific context (use agents/commands)
- Executable tasks (use agents)
- One-time templates (use commands)

### Agents = Autonomous Executors (Active)
**What:** Separate subprocess that can use tools independently
**When:** Complex multi-step tasks requiring autonomous execution
**How:** Launched via Task tool or invoked by Claude
**Activation:** Claude decides when to launch based on task complexity

**Use agents for:**
- Multi-file refactoring across codebase
- Complex research tasks (exploring codebase patterns)
- Large-scale changes requiring coordination
- Tasks that need to read/write/execute autonomously

**Don't use agents for:**
- Simple questions (use skills)
- Single-file edits (Claude can do directly)
- Quick information lookup

### Commands = Project-Specific Workflows (Invoked)
**What:** Slash commands that expand into prompts with context
**When:** Repeatable workflows specific to a project
**How:** Markdown files in `.claude/commands/[name].md`
**Activation:** User types `/command-name`

**Use commands for:**
- Project-specific workflows (marketing messaging, code review)
- Context-heavy tasks (requires project knowledge)
- Repeatable processes you do often
- Combining multiple skills for specific use case

**Don't use commands for:**
- Global knowledge (use skills)
- One-time tasks (just ask directly)
- Complex autonomous work (use agents)

### Subagents = Project-Specific Specialists (Hybrid)
**What:** Project-specific agent definitions in `.claude/subagents/`
**When:** You want specialized roles for a specific project
**How:** Markdown files defining agent expertise and responsibilities
**Activation:** Mentioned directly or launched via Task tool

**Use subagents for:**
- Project-specific roles (backend-engineer for this codebase)
- Domain specialists that need project context
- Coordinated team workflows

**Don't use subagents for:**
- Global expertise (use skills)
- One-off tasks (commands or direct ask)

---

## Skills: Best Practices

### Directory Structure (CRITICAL)

✅ **Correct:**
```
~/.claude/skills/
├── idea-validator/
│   └── SKILL.md
├── nextjs-patterns/
│   └── SKILL.md
└── sales-strategy/
    └── SKILL.md
```

❌ **Wrong - Don't nest:**
```
~/.claude/skills/
└── 08-creative-tools/        ❌ No parent folders
    ├── idea-validator/
    └── launch-planner/
```

**Rule:** Skills must be directly under `~/.claude/skills/[skill-name]/SKILL.md`

### File Structure

```markdown
---
name: skill-name
description: Clear description that matches common query patterns. This determines when the skill activates automatically.
---

# Skill Title

## Core content here...
```

### Description Field Best Practices

The `description` field is **critical** - it determines when your skill activates.

**Good descriptions:**
- Specific about what the skill covers
- Include keywords users would naturally say
- Mention frameworks, tools, or domains explicitly
- 1-2 sentences, comprehensive but scannable

**Examples:**

✅ **Good:**
```yaml
description: Expert REST API design patterns, documentation standards, versioning strategies, authentication approaches, and API best practices for building scalable, maintainable web services.
```
- Includes: "API design", "REST", "authentication", "versioning"
- Would activate for: "How do I version my API?", "What status codes should I use?", "API authentication patterns"

❌ **Bad:**
```yaml
description: API stuff
```
- Too vague, won't match queries

❌ **Also bad:**
```yaml
description: This skill contains comprehensive information about REST API design including but not limited to endpoint structure, HTTP methods, status codes, authentication mechanisms, authorization patterns, versioning strategies, documentation standards, testing approaches, security considerations, performance optimization, caching strategies, rate limiting, error handling, and best practices for building modern web services that scale.
```
- Too long, hard to scan

### Skill Content Structure

**Recommended sections:**

1. **Overview** - What this skill covers
2. **Core Concepts** - Fundamental principles
3. **Practical Patterns** - Real examples with code
4. **Common Mistakes** - What to avoid
5. **Decision Frameworks** - When to use what
6. **Reference** - Quick lookup tables, checklists

**Use:**
- Code examples (practical, not just theory)
- Tables for quick reference
- Checklists for workflows
- Bullet points for scannability
- Clear headings for structure

**Avoid:**
- Conversational tone ("Let me teach you...")
- Questions directed at user ("What do you think?")
- Vague generalities ("it depends...")
- Wall of text (use formatting!)

### Testing Skills

**Verify skill is loaded:**
```bash
# Check skill exists
ls ~/.claude/skills/skill-name/SKILL.md

# Check frontmatter format
head -5 ~/.claude/skills/skill-name/SKILL.md
```

**Test activation:**
Open new Claude session and ask question that should trigger skill:
- Use keywords from description
- Ask specific question in skill's domain
- Look for depth in response (should reference frameworks from skill)

**If skill doesn't activate:**
1. Check file location (must be flat structure)
2. Check description matches query keywords
3. Try more specific question
4. Restart Claude session

---

## Commands: Best Practices

### When to Create a Command

**Good use cases:**
- Marketing message writing for specific company
- Code review following project standards
- Onboarding checklist for new team members
- Project-specific workflows you repeat often

**Bad use cases:**
- General questions (use skills)
- One-time tasks (just ask)
- Global knowledge (use skills)

### Command Structure

```markdown
# Command Title

Brief description of what this command does.

## When to use this mode

List specific scenarios when user should invoke this command.

## Your Approach

### Step-by-step framework for the task

### Context-specific guidelines

## Examples & Templates

Provide practical examples.

## Remember

Key principles and reminders.
```

### Leveraging Skills in Commands

**Commands should reference global skills:**

```markdown
# Sales Communications Command

When writing sales emails, you will leverage:
- `sales-strategy` skill for objection handling frameworks
- `business-messaging` skill for email structure and timing
- `marketing-writer` skill for conversion copy principles

## Your approach
[Command-specific context and Lumière-specific info here]
```

**Why this works:**
- Command provides project context
- Skills provide expert knowledge
- Claude combines both automatically

### Command Naming

**Good names:**
- `/sales` - Clear, short
- `/client-comms` - Descriptive
- `/code-review` - Obvious purpose

**Bad names:**
- `/comm` - Too abbreviated
- `/communications-handler` - Too long
- `/c` - Too cryptic

---

## Agents: Best Practices

### Agent Definition Structure

```markdown
---
name: agent-name
description: What this agent specializes in
---

# Agent Name

## Role
Clear statement of what this agent does

## Expertise
- Specific skill 1
- Specific skill 2

## Responsibilities
What this agent handles in this project

## Tech Stack
Technologies this agent works with

## Common Patterns
Project-specific code patterns

## File Locations
Where this agent typically works

## Quality Checklist
Standards this agent must follow
```

### Project-Specific Context

Agents should include **actual project details:**

```markdown
## Tech Stack
- Next.js 14 (App Router) - located in `app/` directory
- Supabase - client in `lib/supabase/client.ts`
- Tailwind CSS - config in `tailwind.config.ts`

## File Locations
- Components: `components/[feature]/`
- Server Actions: `app/actions/`
- Database queries: `lib/queries/`
```

Not just:
```markdown
## Tech Stack
- Frontend framework
- Backend service
- Styling
```

### Coordination Between Agents

**For complex projects, define how agents work together:**

```markdown
# Backend Engineer Agent

## Collaboration Points

**When working with Frontend Engineer:**
- Backend creates API routes in `app/api/`
- Shares endpoint URLs and types
- Frontend consumes and builds UI

**When working with QA Engineer:**
- Backend writes integration tests
- QA writes E2E tests
- Both coordinate on test data
```

---

## Decision Frameworks

### Should This Be a Skill or Command?

**Questions to ask:**

| Question | Skill | Command |
|----------|-------|---------|
| Is it global knowledge? | ✅ Yes | ❌ No |
| Is it project-specific context? | ❌ No | ✅ Yes |
| Will it be useful in other projects? | ✅ Yes | ❌ No |
| Does it need project file context? | ❌ No | ✅ Yes |
| Is it a repeatable workflow? | ❌ No | ✅ Yes |
| Is it expert domain knowledge? | ✅ Yes | ❌ No |

**Example:**
- "API design patterns" → **Skill** (universal knowledge)
- "Writing sales emails for Lumière Films" → **Command** (project-specific)

### Should This Be One Skill or Multiple?

**Split into multiple if:**
- Each covers a distinct domain (e.g., `training-science` + `nutrition-athletes`)
- Each would activate for different query types
- Total content > 1500 lines (too large for one skill)

**Keep as one if:**
- Concepts are tightly coupled
- User would need both simultaneously
- Combined content < 1000 lines

### Should This Be One Command or Split?

**Split if:**
- Different user intents (e.g., `/sales` vs `/client-comms`)
- Different expertise required (different skills leveraged)
- Different tone/context (pre-sale vs post-sale)

**Keep as one if:**
- Same workflow, just different scenarios
- Single clear mental model
- Splitting would cause confusion

---

## Common Mistakes & Fixes

### Mistake 1: Nested Skill Directories

❌ **Wrong:**
```
~/.claude/skills/
└── category-folder/
    └── skill-name/
        └── SKILL.md
```

✅ **Fix:**
```
~/.claude/skills/
└── skill-name/
    └── SKILL.md
```

### Mistake 2: Vague Skill Descriptions

❌ **Wrong:**
```yaml
description: Helps with Next.js
```

✅ **Fix:**
```yaml
description: Next.js 14+ App Router patterns including Server Components, Server Actions, data fetching, caching strategies, and routing best practices for modern React applications.
```

### Mistake 3: Commands That Are Just Skills

❌ **Wrong:**
A command that teaches general sales strategy with no project context.

✅ **Fix:**
- Create `sales-strategy` skill for general knowledge
- Create `/sales` command that leverages the skill + adds Lumière context

### Mistake 4: Skills That Should Be Commands

❌ **Wrong:**
A skill containing Lumière-specific pricing, templates, and workflows.

✅ **Fix:**
Move project-specific content to `.claude/commands/` in the project.

### Mistake 5: Not Testing After Creation

❌ **Wrong:**
Create skill, assume it works, discover later it never activated.

✅ **Fix:**
Always test in new Claude session with relevant query.

---

## Architecture Patterns

### Pattern 1: Global Skills + Project Commands

**Structure:**
```
~/.claude/skills/          # Global expert knowledge
├── sales-strategy/
├── business-messaging/
└── creative-direction/

project/.claude/commands/  # Project-specific workflows
├── sales.md               # Leverages sales-strategy + business-messaging
└── client-comms.md        # Leverages business-messaging + creative-direction
```

**Benefits:**
- Reusable knowledge across projects
- Commands stay focused on context
- Easy to improve (edit skill once, all commands benefit)

### Pattern 2: Layered Agent Architecture

**Structure:**
```
~/.claude/skills/          # Layer 1: Universal knowledge
├── nextjs-patterns/
└── supabase-mastery/

project/.claude/subagents/ # Layer 2: Project specialists
├── backend-engineer.md    # Uses supabase-mastery + project context
└── frontend-engineer.md   # Uses nextjs-patterns + project context
```

**Benefits:**
- Agents have expert knowledge + project context
- Knowledge layer is reusable
- Agents can work autonomously with expertise

### Pattern 3: Progressive Enhancement

**Start simple:**
1. Create core skills for your domains
2. Use them directly (no commands yet)

**Add as needed:**
3. Add commands when you repeat workflows
4. Add agents when projects need specialists
5. Add subagents when coordination is complex

**Don't:**
- Build everything upfront
- Create commands "just in case"
- Over-engineer before you need it

---

## Maintenance

### When to Update Skills

**Update when:**
- You learn new best practices
- Frameworks/tools get major updates
- You notice gaps in coverage
- Multiple projects need similar additions

**Don't update:**
- For project-specific context (put in commands)
- Every minor tweak (batch updates)

### When to Archive/Delete

**Archive if:**
- Technology is deprecated (but you might reference)
- No longer relevant but has historical value

**Delete if:**
- Completely obsolete
- Was created for one-time use
- Merged into another skill

### Versioning Strategy

**Skills:**
- Update in place (no versioning needed)
- Claude always reads latest version

**Commands:**
- Keep in version control (git)
- Can have project-specific versions

**Agents:**
- Project-specific, evolve with project
- Version control recommended

---

## File Naming Conventions

### Skills
- Use kebab-case: `api-design`, `sales-strategy`
- Descriptive, not abbreviated: `nextjs-patterns` not `njs`
- Match common query terms: `accessibility` not `a11y`

### Commands
- Short, memorable: `/sales`, `/review`
- Action-oriented: `/plan-sprint`, `/write-docs`
- Project context clear: `/lumiere-sales` if multiple projects

### Agents
- Role-based: `backend-engineer.md`, `qa-engineer.md`
- Or function-based: `database-architect.md`, `api-designer.md`

---

## Quick Reference

### Creating a New Skill

1. Decide: Is this global knowledge? (If no → command/agent)
2. Create directory: `~/.claude/skills/skill-name/`
3. Create file: `SKILL.md`
4. Add frontmatter with clear description
5. Write comprehensive content with examples
6. Test in new Claude session
7. Verify activation with relevant query

### Creating a New Command

1. Decide: Is this project-specific? (If no → skill)
2. Navigate to project: `.claude/commands/`
3. Create file: `command-name.md`
4. Define when to use it
5. Reference relevant global skills
6. Add project-specific context
7. Test with `/command-name`

### Creating a New Agent

1. Decide: Does this need autonomous execution?
2. Create in: `.claude/subagents/agent-name.md`
3. Define role, expertise, responsibilities
4. Include actual project tech stack
5. Reference file locations
6. Define collaboration points
7. Test by requesting agent by name

---

## Troubleshooting

**Skill not activating:**
- Check file path (flat structure?)
- Check description keywords
- Try more specific query
- Restart Claude session

**Command not found:**
- Check file is in `.claude/commands/`
- Check filename matches command
- Check you're in correct project directory

**Agent not helping:**
- Be specific in request ("I need backend engineer to...")
- Provide context about what you want done
- Check agent definition is clear

---

## Examples of Good Architecture

### Example 1: Solo Builder SaaS

**Skills:**
- `nextjs-patterns` - Framework expertise
- `supabase-mastery` - Backend expertise
- `indie-hacker` - Solo building strategies

**Commands:**
None needed yet - skills are sufficient

**When to add commands:**
- When you have project-specific workflows
- When you repeat same tasks often

### Example 2: Agency with Multiple Clients

**Skills:**
- `sales-strategy` - Universal sales knowledge
- `business-messaging` - Email craft
- `project-management` - PM frameworks

**Commands (per client project):**
- `/sales` - Client-specific sales context
- `/client-comms` - Client-specific messaging
- `/onboard` - Client onboarding workflow

### Example 3: Large Product Team

**Skills:**
- Domain expertise (programming, design, etc.)

**Subagents:**
- `product-architect.md` - Specs and design
- `backend-engineer.md` - Server implementation
- `frontend-engineer.md` - UI implementation
- `qa-engineer.md` - Testing

**Commands:**
- `/review-pr` - Code review workflow
- `/plan-sprint` - Sprint planning process

---

## Key Principles

1. **Skills are for knowledge, not execution** - They inform, not act
2. **Commands are for workflows, not knowledge** - They provide context, leverage skills
3. **Agents are for autonomy, not simple tasks** - Use when complexity requires it
4. **Start simple, add complexity only when needed** - Don't over-build
5. **Test everything** - Don't assume it works
6. **Maintain separation of concerns** - Knowledge (skills) vs context (commands) vs execution (agents)

---

Use this skill when building or improving your Claude Code system. It ensures consistency, best practices, and effective architecture across all your extensions.
