# Chris's Global Skills Library

Expert knowledge base available across all Claude Code sessions.

## 📚 Installed Skills

### Software Development
- **nextjs-patterns** - Next.js 14+ App Router, Server Components, best practices
- **supabase-mastery** - PostgreSQL, Auth, RLS, Storage, Edge Functions
- **indie-hacker** - Solo builder strategies, launch tactics, sustainable business

### Creative Tools
- **idea-validator** - Brutally honest product evaluation, market analysis
- **idea-generator** - Market gap analysis, creative ideation frameworks
- **launch-planner** - MVP scoping, 2-4 week ship cycles, anti-feature-creep
- **design-guide** - UI/UX standards, accessibility, component patterns
- **roadmap-builder** - Feature prioritization (RICE, impact/effort)

### Domain Expertise
- **video-production-core** - Professional production workflows, standards
- **endurance-training-core** - Training science, periodization, performance

### Business
- **business-management-core** - Strategy, pricing, sales, financial management

---

## 🎯 How Skills Work

Skills are **automatically available** in every Claude Code session. You don't need to explicitly invoke them.

### When Skills Activate

**You ask:** "Should I build this meal prep app idea?"
**Claude uses:** `idea-validator` skill automatically

**You ask:** "How do I implement authentication in Next.js?"
**Claude uses:** `nextjs-patterns` + `supabase-mastery` skills

**You ask:** "Help me prioritize these 10 feature requests"
**Claude uses:** `roadmap-builder` skill

---

## 🚀 Quick Reference

### Product Development
- **Validating ideas** → `idea-validator`
- **Generating ideas** → `idea-generator`
- **Planning MVP** → `launch-planner`
- **Prioritizing features** → `roadmap-builder`

### Technical Implementation
- **Next.js questions** → `nextjs-patterns`
- **Database/auth** → `supabase-mastery`
- **Solo building** → `indie-hacker`
- **UI/UX decisions** → `design-guide`

### Domain Knowledge
- **Video production** → `video-production-core`
- **Training/coaching** → `endurance-training-core`
- **Business strategy** → `business-management-core`

---

## 📁 File Locations

```
~/.claude/skills/
├── 02-video-production/
│   └── SKILL.md
├── 03-endurance-training/
│   └── SKILL.md
├── 05-software-development/
│   ├── nextjs-patterns/SKILL.md
│   ├── supabase-mastery/SKILL.md
│   └── indie-hacker/SKILL.md
├── 07-business-management/
│   └── SKILL.md
└── 08-creative-tools/
    ├── idea-validator/SKILL.md
    ├── idea-generator/SKILL.md
    ├── launch-planner/SKILL.md
    ├── design-guide/SKILL.md
    └── roadmap-builder/SKILL.md
```

---

## 🔧 Adding More Skills

To add new skills, create a new directory with a `SKILL.md` file:

```markdown
---
name: skill-name
description: What this skill does
---

# Skill Content Here
```

Skills in `~/.claude/skills/` are automatically loaded.

---

## 🎬 Project-Specific Subagents

Skills = Global expert knowledge
Subagents = Project-specific execution

To create project subagents:
1. Navigate to project directory
2. Start Claude Code
3. Use the prompt from `~/.claude/PROJECT_SUBAGENT_SETUP_PROMPT.md`

Claude will analyze your project and create tailored subagents in `.claude/subagents/`

---

## 💡 Tips

- **Skills are passive** - They activate when relevant to your question
- **No explicit invocation needed** - Just ask naturally
- **Combine freely** - Claude uses multiple skills together as needed
- **Keep skills updated** - Edit skill files as your knowledge evolves

---

Last updated: 2025-01-03
