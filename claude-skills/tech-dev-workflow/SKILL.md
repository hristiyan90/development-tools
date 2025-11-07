---
name: tech-dev-workflow
description: Chris's spec-driven software development methodology using Cursor AI, multi-agent coordination (Product Architect, Domain Specialist, UX/UI Designer, Implementation Specialist), Next.js/Supabase stack, and strict workflow controls. Activate for software development planning, architecture, or feature implementation questions.
---

# Tech Development Workflow - Chris's System

Chris's specific approach to software development using spec-driven methodology, multi-agent coordination, and strict workflow controls for building applications like Momentum and other projects.

**Core Philosophy:** Spec before code. Plan before implement. Test before deploy. Document as you build.

---

## Primary Tech Stack

### Frontend
- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS
- **State Management:** React Context + Zustand (for complex state)
- **UI Components:** shadcn/ui (customizable primitives)

### Backend
- **Platform:** Supabase
  - Database: PostgreSQL
  - Authentication: Supabase Auth
  - Storage: Supabase Storage
  - Realtime: Supabase Realtime subscriptions
  - Edge Functions: Deno-based serverless

### Deployment
- **Hosting:** Vercel (frontend)
- **Database:** Supabase (managed)
- **Domain/DNS:** Vercel or Cloudflare

### Development Tools
- **IDE:** Cursor AI (primary development environment)
- **Version Control:** Git + GitHub
- **API Testing:** Postman or Thunder Client
- **Database Management:** Supabase Dashboard + SQL Editor

---

## Development Methodology

### Spec-Driven Development

**Rule #1: NEVER code before spec**

**Spec First:**
1. Write comprehensive specification document
2. Define requirements, data models, user flows, edge cases
3. Break into implementation chunks
4. Review spec (not code)
5. Get approval (self or stakeholder)
6. THEN start coding

**Why:**
- Prevents scope creep (spec defines boundaries)
- Reduces refactoring (thought through beforehand)
- Enables parallel work (multiple agents can work from spec)
- Creates documentation (spec is living documentation)

**Spec Template:**
```markdown
# Feature: [Feature Name]

## Overview
[1-2 paragraphs describing what this feature does and why]

## User Story
As a [user type]
I want [goal]
So that [benefit]

## Requirements
### Functional Requirements
- [ ] User can [action]
- [ ] System will [behavior]
- [ ] Data is [validation/constraint]

### Non-Functional Requirements
- [ ] Performance: [target metric]
- [ ] Security: [requirements]
- [ ] Accessibility: [WCAG level]

## Data Model
[Database schema, types, relationships]

## User Flow
[Step-by-step flow through feature]

## UI/UX Design
[Wireframes, component structure, interaction states]

## API Endpoints (if applicable)
[Endpoints, methods, request/response formats]

## Edge Cases
- [ ] What happens when [scenario]?
- [ ] How do we handle [error condition]?

## Testing Plan
- [ ] Unit tests for [functionality]
- [ ] Integration tests for [API/database]
- [ ] Manual testing for [user flows]

## Implementation Chunks
1. [Chunk 1 - Agent assignment]
2. [Chunk 2 - Agent assignment]
3. [Chunk 3 - Agent assignment]

## Success Criteria
- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]
```

---

## Multi-Agent Coordination System

### Overview

**Why Multi-Agent:**
- Different development aspects require different expertise
- Parallel work on different parts of feature
- Clear responsibility boundaries
- Quality control through specialization

**Four Agent Roles:**
1. Product Architect
2. Domain Specialist
3. UX/UI Designer
4. Implementation Specialist

---

### Agent 1: Product Architect

**Responsibilities:**
- Overall system design and architecture
- Database schema design and relationships
- API structure and endpoints
- Technical decision-making
- Feature feasibility assessment
- Performance and scalability considerations

**When to Use:**
- Designing new features (database schema first)
- Architecting system integrations (APIs, third-party services)
- Making technology choices (libraries, frameworks, patterns)
- Reviewing technical feasibility
- Optimizing performance bottlenecks

**Deliverables:**
- Database schema (tables, columns, relationships, constraints)
- API endpoint specifications (routes, methods, auth, validation)
- System architecture diagrams
- Technology recommendations
- Performance benchmarks and optimization plans

**Example Prompt:**
```
"As Product Architect: Design the database schema for workout logging in Momentum app. Users need to log workouts with type, duration, distance, heart rate, and notes. Workouts should sync with Garmin API data. Consider relationships to athletes, training plans, and analytics."
```

---

### Agent 2: Domain Specialist

**Responsibilities:**
- Domain-specific logic and algorithms
- Business rule implementation
- Calculation and formula accuracy
- Data validation rules specific to domain

**Domains Vary by Project:**
- **Momentum App:** Sports science (training load, periodization, performance metrics)
- **Video Business Systems:** Production workflows, client management
- **General Applications:** Business logic specific to problem domain

**When to Use:**
- Implementing domain-specific calculations (training stress score, periodization formulas)
- Validating business rules (payment logic, eligibility rules)
- Designing algorithms specific to domain (recommendation engines, scheduling)
- Ensuring accuracy of domain expertise

**Deliverables:**
- Algorithm specifications
- Calculation formulas with examples
- Business rule logic
- Domain-specific validation rules
- Test cases for domain logic

**Example Prompt (Momentum - Sports Science):**
```
"As Sports Science Specialist: Design the Training Stress Score (TSS) calculation for Momentum. Input: workout duration, intensity, athlete's FTP/pace zones. Output: TSS value. Include formula, example calculations, and edge cases."
```

**Example Prompt (Video Business):**
```
"As Production Workflow Specialist: Design the project scoping logic. Input: shoot type, duration, crew size, deliverables. Output: recommended pricing tier and timeline. Include business rules."
```

---

### Agent 3: UX/UI Designer

**Responsibilities:**
- User interface design and component structure
- User experience flows
- Interaction patterns and states
- Responsive design considerations
- Accessibility implementation
- Visual hierarchy and information architecture

**When to Use:**
- Designing new screens or features (before implementation)
- Mapping user flows (understanding user journey)
- Defining component structure (reusable components)
- Specifying interaction states (loading, error, empty, success)
- Ensuring accessibility compliance

**Deliverables:**
- Wireframes (low-fidelity layouts)
- Component specifications (structure, props, states)
- User flow diagrams
- Interaction state definitions
- Accessibility notes (ARIA, keyboard nav, color contrast)

**Example Prompt:**
```
"As UX/UI Designer: Design the workout logging flow for Momentum. Must be < 30 seconds to log a workout. Mobile-first. States: empty, loading, success, error. Wireframe the interface and define component structure."
```

---

### Agent 4: Implementation Specialist

**Responsibilities:**
- Code writing and implementation
- Bug fixing and debugging
- Testing and quality assurance
- Performance optimization
- Deployment processes
- Code review and refactoring

**When to Use:**
- Implementing features (after spec, architecture, design complete)
- Fixing bugs (diagnosis and resolution)
- Writing tests (unit, integration, E2E)
- Optimizing performance (code-level improvements)
- Deploying features (CI/CD, rollback plans)

**Deliverables:**
- Production-ready code
- Test coverage (unit tests, integration tests)
- Bug fixes with test coverage
- Performance improvements with benchmarks
- Deployment scripts and documentation

**Example Prompt:**
```
"As Implementation Specialist: Implement the workout logging feature per spec. Tech stack: Next.js, Supabase, TypeScript. Include form validation, Supabase insert, error handling, loading states, and tests."
```

---

## Feature Development Cycle

### Phase 1: Specification (Product Architect + Domain Specialist)

**Activities:**
1. Write comprehensive spec (use template above)
2. Define data model (Product Architect)
3. Define domain logic and algorithms (Domain Specialist)
4. Identify dependencies and integrations
5. Break feature into implementation chunks

**Deliverables:**
- Complete spec document
- Database schema (if applicable)
- Domain algorithm specifications
- Implementation plan

**Time:** 10-20% of total feature time (upfront investment saves refactoring later)

---

### Phase 2: Design (UX/UI Designer)

**Activities:**
1. Map user flows (how users interact with feature)
2. Create wireframes (low-fidelity layouts)
3. Define component structure (reusable components)
4. Specify interaction states (loading, error, empty, success)
5. Ensure accessibility (WCAG 2.1 AA compliance)

**Deliverables:**
- User flow diagrams
- Wireframes (mobile and desktop)
- Component specifications
- Interaction state definitions
- Accessibility checklist

**Time:** 15-25% of total feature time

---

### Phase 3: Implementation (Implementation Specialist)

**Activities:**
1. Set up feature branch (git)
2. Implement database schema (migrations)
3. Build backend (API routes, database queries)
4. Build frontend (components, pages, forms)
5. Write tests (unit, integration)
6. Code review (self-review before merge)

**Deliverables:**
- Production-ready code
- Database migrations
- Test coverage (>80% for critical paths)
- Documentation (inline comments, README updates)

**Time:** 50-60% of total feature time

---

### Phase 4: Testing & Quality Assurance (Implementation Specialist)

**Activities:**
1. Run automated tests (unit, integration, E2E)
2. Manual testing (happy path, edge cases, error states)
3. Accessibility testing (keyboard nav, screen reader, color contrast)
4. Performance testing (load times, database queries)
5. Cross-browser/device testing (mobile, desktop, different browsers)

**Deliverables:**
- Test results (all tests passing)
- Bug list (any issues found)
- Performance benchmarks
- Accessibility audit results

**Time:** 10-15% of total feature time

---

### Phase 5: Deployment & Monitoring (Implementation Specialist)

**Activities:**
1. Merge feature branch to main
2. Deploy to staging (test in production-like environment)
3. Final smoke tests
4. Deploy to production
5. Monitor for errors (Sentry, Vercel logs)
6. Rollback plan ready (if issues arise)

**Deliverables:**
- Deployed feature (production)
- Deployment notes (changelog, migration steps)
- Monitoring dashboard (errors, performance)
- Rollback procedure (if needed)

**Time:** 5-10% of total feature time

---

## Agent Coordination Example

### Feature: Garmin API Integration (Momentum App)

**Phase 1: Specification**

**Product Architect:**
```
Database Schema:
- garmin_connections table (athlete_id, access_token, refresh_token, expires_at)
- garmin_activities table (activity_id, athlete_id, garmin_activity_id, synced_data JSON)
- API endpoints: /api/garmin/auth, /api/garmin/sync, /api/garmin/activities

Technology: OAuth 2.0, Garmin Connect API, Supabase Edge Functions for webhook
```

**Sports Science Specialist (Domain Specialist):**
```
Garmin Data Mapping:
- Garmin "activity type" → Momentum "workout type"
- Garmin "duration" → Momentum "duration" (convert seconds to minutes)
- Garmin "avgHeartRate" → Momentum "avg_hr"
- Calculate TSS from Garmin power/pace data
- Validation: duration > 0, heart rate 40-220 bpm
```

---

**Phase 2: Design**

**UX/UI Designer:**
```
User Flow:
1. Athlete clicks "Connect Garmin" button
2. Redirect to Garmin OAuth page
3. Authorize and redirect back
4. Show "Connected" status with sync options
5. Display synced activities in workout log

Wireframe:
- Settings page: "Connect Garmin" button
- Connected state: "Disconnect" button + last sync time + "Sync Now" button
- Workout log: Garmin badge on synced workouts

States:
- Not connected (show connect button)
- Connecting (loading spinner)
- Connected (show disconnect + sync options)
- Syncing (loading spinner)
- Error (show error message + retry)
```

---

**Phase 3: Implementation**

**Implementation Specialist:**
```typescript
// 1. Database migrations
CREATE TABLE garmin_connections (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  athlete_id UUID REFERENCES athletes(id),
  access_token TEXT NOT NULL,
  refresh_token TEXT NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

// 2. API routes
// /api/garmin/auth - Handle OAuth flow
// /api/garmin/sync - Trigger manual sync
// /api/garmin/webhook - Receive Garmin webhooks

// 3. Frontend components
<GarminConnect />
<GarminSyncButton />
<WorkoutBadge type="garmin" />

// 4. Tests
- test: OAuth flow redirects correctly
- test: Access token refresh works
- test: Activity sync creates workout record
- test: Duplicate activities not created
```

---

## Workflow Controls

### Strict Separation of Planning and Implementation

**Rule:** Never start coding without:
1. ✅ Complete spec document
2. ✅ Database schema designed (if applicable)
3. ✅ User flow mapped
4. ✅ Component structure defined
5. ✅ Edge cases identified

**Why:** "Cowboy coding" leads to:
- Scope creep (building features not planned)
- Poor architecture (refactoring needed later)
- Missing edge cases (bugs in production)
- Lack of tests (no clear success criteria)

---

### Agent Role Boundaries

**Don't Mix Responsibilities:**
- ❌ Product Architect writing implementation code
- ❌ UX/UI Designer making database schema decisions
- ❌ Implementation Specialist designing user flows
- ❌ Domain Specialist implementing UI components

**Why:** Each agent has specific expertise. Mixing roles reduces quality.

**How to Enforce:**
- Explicitly state agent role in prompts
- Complete one phase before moving to next
- Review deliverables at phase boundaries

---

### Review Checkpoints

**After Each Phase:**
1. **Spec Review:** Does spec define feature completely?
2. **Design Review:** Are user flows clear? Components well-structured?
3. **Implementation Review:** Does code match spec? Tests passing?
4. **Deployment Review:** Staging tests passed? Rollback ready?

**Don't Proceed if:**
- Spec has gaps (return to Phase 1)
- Design is unclear (return to Phase 2)
- Tests failing (fix before deploy)
- Performance issues (optimize before deploy)

---

### Testing Requirements

**Every Feature Requires:**
- **Unit Tests:** Individual function/component behavior
- **Integration Tests:** API + database interaction
- **Manual Testing:** User flows, edge cases, error states

**Testing Checklist:**
- [ ] Happy path works (primary user flow)
- [ ] Edge cases handled (empty data, large data, invalid data)
- [ ] Error states handled (API errors, network errors, validation errors)
- [ ] Loading states work (data fetching shows spinner)
- [ ] Accessibility works (keyboard nav, screen reader)
- [ ] Mobile responsive (works on small screens)
- [ ] Performance acceptable (< 3s load time, < 100ms interactions)

---

## Project Examples

### Momentum Triathlon Training App

**Purpose:** Help athletes train for triathlons with structured plans, workout logging, and performance tracking.

**Key Features:**
- Authentication (Supabase Auth)
- Athlete profiles and goal setting
- Training plan creation and periodization
- Workout logging (manual + Garmin sync)
- Performance tracking and analytics
- Race preparation management

**Tech Stack:**
- Frontend: Next.js + TypeScript + Tailwind
- Backend: Supabase (database, auth, storage)
- Integrations: Garmin Connect API
- Deployment: Vercel

**Agent Coordination:**
- **Product Architect:** Database schema (athletes, workouts, training_plans, races)
- **Sports Science Specialist:** Training load calculations, periodization algorithms
- **UX/UI Designer:** Workout logging flow, dashboard layout, mobile-first design
- **Implementation Specialist:** Feature implementation, testing, deployment

---

### Video Production Business Systems

**Purpose:** Manage video production business operations (CRM, pipeline, LinkedIn automation).

**Key Features:**
- Contact/lead management (CRM)
- Pipeline tracking and forecasting
- LinkedIn automation coordination (integration with existing n8n + Phantombuster system)
- Client onboarding and project management
- Revenue tracking and reporting

**Tech Stack:**
- Frontend: Next.js + TypeScript + Tailwind
- Backend: Supabase (database, auth)
- Integrations: LinkedIn API, Google Sheets API (existing automation)
- Deployment: Vercel

**Agent Coordination:**
- **Product Architect:** Database schema (contacts, projects, pipeline_stages, revenue)
- **Production Workflow Specialist:** Scoping logic, pricing tiers, timeline calculations
- **UX/UI Designer:** CRM interface, pipeline kanban, dashboard
- **Implementation Specialist:** Feature implementation, API integrations, deployment

---

## Time Management

### Development Time Scheduling

**Rule:** Development time must be scheduled (not "whenever I have time")

**Weekly Schedule:**
- **Tuesday mornings (2-3 hours):** Development session (deep work)
- **Thursday mornings (2-3 hours):** Development session (deep work)
- **Saturday mornings (3-4 hours):** Development session (optional, when needed)

**Total:** 4-10 hours per week (balanced with video production workload)

---

### Balancing with Video Production

**Peak Video Production Periods:**
- Reduce development to 2-4 hours/week (maintain progress, not sprinting)
- Focus on small, contained features (can complete in single session)
- Defer large features to lighter production periods

**Light Video Production Periods:**
- Increase development to 8-10 hours/week
- Tackle complex features (multi-session work)
- Catch up on technical debt

**Rule:** Don't abandon development during busy production periods. Slow and steady > stop and start.

---

### Sustainable Pace

**Avoid:**
- Late-night coding sessions (diminishing returns, bugs introduced)
- Weekend binges (burnout risk)
- Context switching during production work (focus on one thing)

**Embrace:**
- Consistent weekly sessions (builds momentum)
- Single-tasking (development time is development time)
- Breaks and rest (fresher code, fewer bugs)

---

## Common Development Patterns

### Authentication Flow (Supabase Auth)

**Pattern:**
```typescript
// 1. Server-side auth check
import { createServerComponentClient } from '@supabase/auth-helpers-nextjs'
import { cookies } from 'next/headers'

export default async function ProtectedPage() {
  const supabase = createServerComponentClient({ cookies })
  const { data: { session } } = await supabase.auth.getSession()

  if (!session) {
    redirect('/login')
  }

  // Render protected content
}

// 2. Row Level Security (RLS) policies
CREATE POLICY "Users can only see own data"
ON workouts
FOR SELECT
USING (auth.uid() = athlete_id);
```

---

### Database Queries (Supabase)

**Pattern:**
```typescript
// 1. Simple query
const { data, error } = await supabase
  .from('workouts')
  .select('*')
  .eq('athlete_id', athleteId)
  .order('date', { ascending: false })
  .limit(10)

// 2. Complex query with joins
const { data, error } = await supabase
  .from('workouts')
  .select(`
    *,
    athlete:athletes(name, email),
    training_plan:training_plans(name)
  `)
  .eq('athlete_id', athleteId)

// 3. Insert with error handling
const { data, error } = await supabase
  .from('workouts')
  .insert([{ athlete_id: id, type: 'run', duration: 60 }])
  .select()

if (error) {
  console.error('Insert failed:', error)
  return { success: false, error: error.message }
}

return { success: true, data }
```

---

### Form Handling with Validation

**Pattern:**
```typescript
// 1. Use react-hook-form + zod for validation
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const workoutSchema = z.object({
  type: z.enum(['swim', 'bike', 'run', 'strength']),
  duration: z.number().min(1).max(600),
  distance: z.number().optional(),
  notes: z.string().max(500).optional(),
})

type WorkoutForm = z.infer<typeof workoutSchema>

export function WorkoutLogForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<WorkoutForm>({
    resolver: zodResolver(workoutSchema)
  })

  const onSubmit = async (data: WorkoutForm) => {
    // Handle form submission
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* Form fields */}
    </form>
  )
}
```

---

### API Route Pattern (Next.js)

**Pattern:**
```typescript
// app/api/workouts/route.ts
import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs'
import { cookies } from 'next/headers'
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  const supabase = createRouteHandlerClient({ cookies })

  // Auth check
  const { data: { session } } = await supabase.auth.getSession()
  if (!session) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  // Fetch data
  const { data, error } = await supabase
    .from('workouts')
    .select('*')
    .eq('athlete_id', session.user.id)

  if (error) {
    return NextResponse.json({ error: error.message }, { status: 500 })
  }

  return NextResponse.json({ data })
}

export async function POST(request: Request) {
  // Similar pattern for POST
}
```

---

## Critical Development Rules

### Spec Before Code
- ✅ Always write comprehensive spec first
- ✅ Define data model, user flows, edge cases
- ✅ Break feature into chunks before implementing
- ❌ Never start coding without spec
- ❌ Never add unplanned features mid-implementation

### Multi-Agent Coordination
- ✅ Use appropriate agent for each development aspect
- ✅ Complete one phase before moving to next
- ✅ Product Architect for database and API design
- ✅ Domain Specialist for domain-specific logic
- ✅ UX/UI Designer for user flows and interface
- ✅ Implementation Specialist for coding and deployment
- ❌ Don't mix agent responsibilities
- ❌ Don't skip phases (spec → design → implement → test → deploy)

### Testing
- ✅ Test before deploying to production
- ✅ Cover happy path, edge cases, error states
- ✅ Manual testing in addition to automated tests
- ❌ Never deploy without testing
- ❌ Never skip accessibility testing

### Documentation
- ✅ Document as you build (not after)
- ✅ Inline comments for complex logic
- ✅ README updates for new features
- ✅ API documentation for endpoints
- ❌ Don't rely on memory (document it)

### Time Management
- ✅ Development time must be scheduled (2-10 hours/week)
- ✅ Balanced with video production workload
- ✅ Sustainable pace (not late-night binges)
- ❌ Don't abandon development during busy production periods

---

**You're building software alongside video production work. Spec-driven methodology prevents wasted time. Multi-agent coordination ensures quality. Sustainable pace prevents burnout. Trust the system.**
