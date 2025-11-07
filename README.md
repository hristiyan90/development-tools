# 🛠️ Development Tools

Reusable code, templates, skills, and automation tools. This is the central repository for all development assets that accelerate project creation and maintain consistency.

## Contents

### claude-skills/
**32 Claude Code skills** synced from `~/.claude/skills/`

**Chris-Specific Skills (4):**
- `chris-video-business/` - Complete video production business system
- `personal-optimization/` - Training, nutrition, meditation, knowledge
- `tech-dev-workflow/` - Spec-driven development methodology
- `ui-ux-designer/` - UI/UX design process (general skill)

**Strengthened General Skills (6):**
- `marketing-writer/` - Complete marketing copywriting (1141 lines)
- `sales-strategy/` - Advanced sales methodology (956 lines)
- `marketing-strategy/` - ICP development and funnel optimization (1128 lines)
- `business-messaging/` - Brand voice and messaging
- `creative-direction/` - Video production creative direction
- `life-coach/` - Life optimization and coaching

**Other Skills (22):**
- Product: `idea-validator`, `idea-generator`, `launch-planner`, `roadmap-builder`, `product-development`
- Development: `nextjs-patterns`, `supabase-mastery`, `api-design`, `database-design`, `claude-code-patterns`
- Business: `indie-hacker`, `business-management`
- Other: See full list in `claude-skills/` directory

**Sync Strategy:**
- Skills in this repo = backup and version control
- Skills in `~/.claude/skills/` = active use in CLI
- Top 20 skills = uploaded to claude.ai for app/browser use

### nextjs-templates/
**Next.js project boilerplates for rapid development**

**supabase-starter/**
- Next.js 14+ with TypeScript
- Supabase auth configured
- Database schema template
- RLS policies
- API routes structure
- Tailwind CSS setup

**saas-template/**
- Complete SaaS boilerplate
- User authentication
- Subscription management
- Admin dashboard
- Email templates
- Payment integration (Stripe)

**landing-page/**
- Marketing landing page
- SEO optimized
- Conversion-focused
- Analytics integrated
- Form handling
- CTA components

### supabase-utilities/
**Reusable Supabase helpers and patterns**

**auth-patterns/**
- Email/password auth
- OAuth providers (Google, GitHub)
- Magic link auth
- Session management
- Protected routes

**rls-policies/**
- User-based policies
- Role-based access control
- Multi-tenancy patterns
- Security templates

**migrations/**
- Common schema patterns
- Migration scripts
- Seed data templates
- Database functions

### automation-scripts/
**Shell scripts and automation tools**

**deployment/**
- Vercel deployment scripts
- Environment setup
- Database migrations
- Build optimization

**backup/**
- Database backup automation
- GitHub sync scripts
- Asset backup to cloud
- Scheduled backup jobs

**monitoring/**
- Uptime monitoring
- Error logging
- Performance tracking
- Alert notifications

### ui-components/
**Reusable React components**

**buttons/**
- Primary, secondary, tertiary
- Icon buttons
- Loading states
- Disabled states
- Size variations

**forms/**
- Input fields
- Text areas
- Select dropdowns
- Radio buttons
- Checkboxes
- Form validation
- Error states

**layouts/**
- Page layouts
- Grid systems
- Containers
- Responsive wrappers
- Navigation components

## Usage

### Starting a New Project

**1. Choose Template:**
```bash
cd ~/Documents/GitHub/development-tools/nextjs-templates
cp -r supabase-starter ~/Documents/GitHub/product-ventures/[new-project]
```

**2. Configure Project:**
```bash
cd ~/Documents/GitHub/product-ventures/[new-project]
npm install
# Update .env.local with Supabase credentials
# Update package.json with project details
```

**3. Initialize Git:**
```bash
git init
git add .
git commit -m "Initial commit from supabase-starter template"
```

**4. Use Skills:**
```bash
# Open in Claude Code
# Use tech-dev-workflow skill for spec-driven development
# Use ui-ux-designer skill for design planning
```

### Reusing Components

**Copy UI Component:**
```bash
cp ~/Documents/GitHub/development-tools/ui-components/buttons/PrimaryButton.tsx \
   ~/Documents/GitHub/product-ventures/[project]/components/
```

**Copy Supabase Utility:**
```bash
cp ~/Documents/GitHub/development-tools/supabase-utilities/auth-patterns/magic-link.ts \
   ~/Documents/GitHub/product-ventures/[project]/lib/auth/
```

### Running Automation Scripts

**Deploy to Vercel:**
```bash
~/Documents/GitHub/development-tools/automation-scripts/deployment/vercel-deploy.sh [project-name]
```

**Backup Database:**
```bash
~/Documents/GitHub/development-tools/automation-scripts/backup/supabase-backup.sh [project-name]
```

## Tech Stack Standards

### Frontend
**Framework:** Next.js 14+ (App Router)
**Language:** TypeScript (strict mode)
**Styling:** Tailwind CSS
**UI Library:** shadcn/ui (optional)
**Icons:** Lucide React

### Backend
**Database:** Supabase (PostgreSQL)
**Auth:** Supabase Auth
**Storage:** Supabase Storage
**Functions:** Supabase Edge Functions
**API:** Next.js API Routes

### DevOps
**Hosting:** Vercel
**Version Control:** Git + GitHub
**CI/CD:** Vercel auto-deploy
**Monitoring:** Vercel Analytics
**IDE:** Cursor AI

### Code Quality
**Linting:** ESLint
**Formatting:** Prettier
**Type Checking:** TypeScript strict
**Testing:** Vitest + Testing Library (add as needed)

## Development Methodology

### Spec-Driven Development

**NEVER code before writing a spec.**

1. **Write Spec** (with Product Architect)
   - Database schema
   - API endpoints
   - User flows
   - Technical requirements

2. **Design** (with UX/UI Designer)
   - Wireframes
   - User journeys
   - Component hierarchy
   - Interaction patterns

3. **Implement** (with Implementation Specialist)
   - Code to spec
   - Test as you go
   - Refactor for quality
   - Document decisions

4. **Review** (with Domain Specialist)
   - Logic correctness
   - Performance
   - Security
   - Edge cases

See `~/Documents/GitHub/development-tools/claude-skills/tech-dev-workflow/` for complete methodology.

## Contributing to This Repo

### Adding New Skills
```bash
# Create skill in ~/.claude/skills/
# Then sync to this repo
cp -r ~/.claude/skills/[new-skill] \
   ~/Documents/GitHub/development-tools/claude-skills/

# Commit to Git
cd ~/Documents/GitHub/development-tools
git add claude-skills/[new-skill]
git commit -m "Add [new-skill] skill"
git push origin main
```

### Adding New Templates
```bash
cd ~/Documents/GitHub/development-tools/nextjs-templates
mkdir [new-template]
# Build template
# Document in template's README
# Commit to Git
```

### Adding New Components
```bash
cd ~/Documents/GitHub/development-tools/ui-components/[category]
# Create component file
# Add TypeScript types
# Add usage example in comments
# Commit to Git
```

## Syncing Skills

**From Local to This Repo:**
```bash
# Copy all skills
cp -r ~/.claude/skills/* ~/Documents/GitHub/development-tools/claude-skills/

# Commit changes
cd ~/Documents/GitHub/development-tools
git add claude-skills/
git commit -m "Sync skills from local"
git push origin main
```

**From This Repo to Local:**
```bash
# Copy all skills back
cp -r ~/Documents/GitHub/development-tools/claude-skills/* ~/.claude/skills/
```

**To claude.ai (Top 20 only):**
1. Package skills as ZIPs (see Downloads folder)
2. Go to https://claude.ai → Settings → Capabilities
3. Upload each skill ZIP individually
4. Maximum 20 skills per account

## Quick Reference

**Standard Project Setup:**
1. Copy template from `nextjs-templates/`
2. Install dependencies: `npm install`
3. Configure `.env.local`
4. Initialize Git
5. Use Claude Code with skills
6. Deploy to Vercel

**Standard Component Structure:**
```typescript
// Component.tsx
import React from 'react'

interface ComponentProps {
  // Props
}

export const Component: React.FC<ComponentProps> = (props) => {
  // Implementation
  return <div>...</div>
}
```

**Standard Skill Structure:**
```
skill-name/
├── SKILL.md        # Main skill content
└── examples/       # Optional examples
```

---

**Related Folders:**
- `~/Documents/GitHub/product-ventures/` - Use these tools here
- `~/Documents/GitHub/documentation/tech-stack-guide/` - Technical documentation
- `~/.claude/skills/` - Active skills for CLI use
