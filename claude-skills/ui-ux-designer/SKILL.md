---
name: ui-ux-designer
description: Complete UI/UX design process from user research through wireframing, prototyping, interaction design, visual design, and usability testing. Covers information architecture, user flows, accessibility (WCAG 2.1 AA), design systems, and Figma workflows. Activate for any UI/UX design questions.
---

# UI/UX Designer - Complete Design Process

Comprehensive UI/UX design methodology from user research through final design handoff, covering all aspects of creating user-centered digital products.

**Core Philosophy:** User needs first. Test early and often. Accessibility is not optional. Design is a process, not an event.

---

## User Research & Discovery

### Purpose
Understand who you're designing for and what problems you're solving BEFORE designing solutions.

---

### User Interviews

**When to Conduct:**
- Before designing new product or feature
- When redesigning existing product
- To validate assumptions
- To understand pain points

**Interview Structure (45-60 mins):**

**1. Introduction (5 mins):**
- Thank them for time
- Explain purpose (learning about their needs, not selling)
- Get consent to record (if recording)
- Set expectations (no wrong answers, think aloud)

**2. Background (10 mins):**
- Tell me about your role/daily work
- What tools do you currently use for [task]?
- Walk me through a typical day

**3. Current Behavior (20 mins):**
- Describe a recent time you [relevant task]
- What was your goal?
- What steps did you take?
- What worked well? What was frustrating?
- How did you work around problems?

**4. Pain Points (10 mins):**
- What's the hardest part about [task]?
- If you had a magic wand, what would you change?
- What takes too long? What's confusing?

**5. Wrap-Up (5 mins):**
- Anything else we should know?
- Can we follow up with you for testing?

**Best Practices:**
- ✅ Ask open-ended questions ("Tell me about..." not "Do you...?")
- ✅ Ask for specific examples ("Describe a recent time..." not hypotheticals)
- ✅ Listen more than talk (80/20 rule)
- ✅ Dig deeper ("Tell me more about that", "Why is that frustrating?")
- ❌ Don't lead the witness ("Would this solution work?" → "How might you solve this?")
- ❌ Don't pitch your ideas (you're learning, not selling)
- ❌ Don't interrupt (let silence hang, they'll fill it)

---

### User Personas

**Purpose:** Create archetypes of your users to keep team aligned on who they're building for.

**Persona Template:**
```
Name: [Memorable name]
Role: [Job title or user type]
Age: [Range]
Tech Savviness: [Low/Medium/High]

Background:
- [Brief description of their world]

Goals:
- [What they want to achieve]
- [What success looks like]

Pain Points:
- [Primary frustration]
- [Secondary frustration]
- [What they struggle with]

Behaviors:
- [How they work now]
- [Tools they use]
- [Workarounds they've created]

Needs from Product:
- [Must have]
- [Nice to have]

Quote:
"[Something they said in interview that captures their mindset]"
```

**Example Persona:**
```
Name: Sarah the Solopreneur
Role: Freelance Marketing Consultant
Age: 32-45
Tech Savviness: Medium-High

Background:
Sarah runs her own marketing consultancy with 3-5 small business clients. She manages everything herself - client calls, strategy, execution, invoicing.

Goals:
- Deliver great work to clients efficiently
- Maintain work-life balance (not working weekends)
- Grow to 5-8 clients without hiring help

Pain Points:
- Juggling multiple client projects gets chaotic
- Forgets follow-ups and deadlines
- Spends too much time on admin (invoicing, scheduling)

Behaviors:
- Uses mix of tools (Google Sheets, Notion, Trello)
- Checks email compulsively (afraid of missing something)
- Works in batches (one client day, another client next day)

Needs from Product:
- Must have: See all client work in one place, automated reminders
- Nice to have: Invoicing integration, time tracking

Quote:
"I love the client work, but I spend half my time just trying to stay organized. There has to be a better way."
```

**How to Use Personas:**
- Reference during design decisions ("Would Sarah understand this?")
- Share with team (everyone designing for same person)
- Update as you learn more (living document)

---

### Jobs-to-be-Done (JTBD)

**Framework:** People don't buy products, they "hire" them to do a job.

**JTBD Template:**
```
When [situation],
I want to [motivation],
So I can [expected outcome].
```

**Examples:**
```
When I'm commuting to work,
I want to consume educational content,
So I can feel productive during otherwise wasted time.
→ Hire: Podcasts

When I'm meeting someone for coffee,
I want to quickly find a nearby place with good reviews,
So I don't waste time deciding and look prepared.
→ Hire: Google Maps

When I finish a long run,
I want to immediately log my workout,
So I can track progress without forgetting details.
→ Hire: Workout logging app
```

**Why JTBD Matters:**
- Focuses on user goals (not features)
- Reveals what you're competing with (not just direct competitors)
- Informs prioritization (does this help them do the job?)

---

## Information Architecture

### Purpose
Organize and structure content so users can find what they need intuitively.

---

### Site Mapping

**Process:**
1. List all content and functionality
2. Group related items
3. Create hierarchy (primary → secondary → tertiary navigation)
4. Label groups (clear, user-friendly terms)
5. Test with card sorting or tree testing

**Example Site Map:**
```
Home
├── Features
│   ├── Feature 1
│   ├── Feature 2
│   └── Feature 3
├── Pricing
│   ├── Plans
│   ├── FAQ
│   └── Enterprise
├── Resources
│   ├── Blog
│   ├── Documentation
│   ├── Case Studies
│   └── Support
├── About
│   ├── Company
│   ├── Team
│   └── Careers
└── Login / Sign Up
```

**IA Principles:**
- **Clear:** Labels are understandable (not clever)
- **Findable:** Important content is ≤ 3 clicks deep
- **Scalable:** Structure can grow without breaking
- **Consistent:** Similar content structured similarly

---

### Card Sorting

**Purpose:** Understand how users naturally group and label information.

**Process:**
1. Write each piece of content on a card
2. Give stack of cards to users
3. Ask them to group cards into categories that make sense
4. Ask them to name each category
5. Analyze patterns across multiple users

**Types:**
- **Open sort:** Users create their own categories
- **Closed sort:** You provide categories, users sort cards into them

**Use Results:**
- Navigation structure
- Menu labels
- Content organization

---

## User Flows & Journey Mapping

### Purpose
Map how users move through your product to accomplish goals.

---

### User Flow Diagram

**Components:**
- **Entry Point:** Where user starts (home, email link, search result)
- **Actions:** What user does (click, type, select)
- **Decisions:** System or user decisions (yes/no branches)
- **Screens:** Pages or views user sees
- **Exit Point:** Where user ends (success, failure, abandonment)

**Flow Diagram Format:**
```
[Entry: Landing Page]
    ↓
[Action: Click "Sign Up"]
    ↓
[Screen: Registration Form]
    ↓
[Action: Fill form and submit]
    ↓
<Decision: Valid email?>
    ├── No → [Screen: Error message] → [Back to form]
    └── Yes → [Screen: Verify email] → [Screen: Onboarding] → [Exit: Dashboard]
```

---

### Journey Mapping Template

**For Each Stage:**
```
STAGE: [Awareness / Consideration / Decision / Use / Advocacy]

User Goals:
- [What they want to achieve]

User Actions:
- [What they do]

Touchpoints:
- [Where they interact with product]

Pain Points:
- [What frustrates them]
- [What slows them down]

Emotions:
- [How they feel] (😟 😐 😊)

Opportunities:
- [How we can improve]
```

**Example: SaaS Signup Journey**
```
STAGE 1: Discovery
User Goals: Find solution to problem
User Actions: Google search, read reviews, visit website
Touchpoints: Search results, homepage, pricing page
Pain Points: Unclear if it solves their specific problem
Emotions: Curious but skeptical 😐
Opportunities: Clearer value prop on homepage, specific use case examples

STAGE 2: Signup
User Goals: Try it out quickly
User Actions: Click "Start Free Trial", fill form
Touchpoints: Signup form
Pain Points: Form asks too many questions
Emotions: Eager but impatient 😟
Opportunities: Reduce form fields (email + password only)

STAGE 3: First Use
User Goals: Achieve quick win
User Actions: Complete onboarding, try core feature
Touchpoints: Onboarding flow, dashboard, feature UI
Pain Points: Not sure where to start
Emotions: Confused then relieved when they figure it out 😟→😊
Opportunities: Guided onboarding with sample data
```

---

## Wireframing & Prototyping

### Purpose
Quickly visualize ideas and test them before investing in high-fidelity design and development.

---

### Low-Fidelity Wireframes

**When to Use:**
- Early exploration (many ideas, fast iteration)
- Internal alignment (getting team on same page)
- Structure before visual design

**Tools:**
- Paper and pen (fastest)
- Figma (low-fi wireframe kits)
- Balsamiq (purpose-built for wireframes)
- Whiteboard + photos

**What to Include:**
- Layout structure (boxes for content areas)
- Navigation elements
- Content hierarchy (headlines, body text)
- Call-to-action placement
- Labels (not final copy)

**What to Exclude:**
- Colors (grayscale only)
- Real images (use boxes with X)
- Final copy (use Lorem Ipsum or placeholders)
- Detailed styling

**Example Low-Fi Wireframe:**
```
┌──────────────────────────────────┐
│ [Logo]    Home  Features  Pricing│
├──────────────────────────────────┤
│                                  │
│    Headline Goes Here            │
│    Subheadline provides context  │
│                                  │
│    [CTA Button]                  │
│                                  │
│    [ Image placeholder ]         │
│                                  │
├──────────────────────────────────┤
│  Feature 1   Feature 2   Feature 3│
│  --------   --------   --------  │
│  Lorem ipsum dolor sit amet      │
│  consectetur adipiscing elit     │
└──────────────────────────────────┘
```

---

### High-Fidelity Prototypes

**When to Use:**
- User testing (realistic enough to get feedback)
- Stakeholder presentations (communicating vision)
- Developer handoff (specs for implementation)

**Tools:**
- Figma (most common, web-based collaboration)
- Sketch (Mac only, plugin ecosystem)
- Adobe XD (part of Creative Cloud)

**What to Include:**
- Final visual design (colors, typography, images)
- Interaction states (hover, active, disabled)
- Real or realistic content
- Micro-interactions (animations, transitions)
- Edge cases (empty states, errors, loading)

---

### Progressive Disclosure

**Principle:** Don't show everything at once. Reveal complexity gradually.

**Techniques:**
- **Accordion:** Expandable sections (show summary, hide details until clicked)
- **Tabs:** Group related content, show one at a time
- **Steppers:** Multi-step forms (one step at a time)
- **Show More:** Truncate long content with "Show More" button
- **Tooltips:** Hide explanatory text until hover/click

**Example: Complex Form**
```
❌ Bad: Show all 20 fields at once (overwhelming)

✅ Good: Step-by-step
Step 1: Basic Info (3 fields)
Step 2: Details (5 fields)
Step 3: Preferences (4 fields)
Step 4: Review & Submit
```

---

## Interaction Design

### Purpose
Define how interface elements behave when users interact with them.

---

### Interaction States

**Every Interactive Element Needs:**
- **Default:** Resting state (how it looks normally)
- **Hover:** Mouse over state (visual feedback)
- **Active/Pressed:** Click/tap state (immediate feedback)
- **Focus:** Keyboard focus state (accessibility)
- **Disabled:** Not currently interactive (grayed out)
- **Loading:** Action in progress (spinner, skeleton)
- **Success:** Action completed (green checkmark, confirmation)
- **Error:** Action failed (red outline, error message)

**Example: Button States**
```
Default:     [Submit]           (blue background, white text)
Hover:       [Submit]           (darker blue, cursor pointer)
Active:      [Submit]           (even darker blue, slight scale down)
Focus:       [Submit]           (blue + outline for keyboard users)
Disabled:    [Submit]           (gray background, not clickable)
Loading:     [⟳ Submitting...]  (spinner + text change)
Success:     [✓ Submitted]      (green, brief confirmation)
Error:       [! Try Again]      (red, error message below)
```

---

### Micro-Interactions

**Definition:** Small, contained moments of interaction (button click, form validation, loading indicator).

**Purpose:**
- Provide feedback (user knows system received input)
- Prevent errors (show validation before submission)
- Communicate status (loading, success, error)
- Add delight (subtle animations)

**Good Micro-Interactions:**
- **Quick:** 200-400ms (feels instant)
- **Purposeful:** Communicates something useful
- **Subtle:** Doesn't distract from task

**Examples:**
- ✅ Button scales down slightly on click (tactile feedback)
- ✅ Input field shakes when validation fails (clear error signal)
- ✅ Checkmark animates in when save succeeds (confirmation)
- ✅ Skeleton loading (shows structure while content loads)
- ❌ Unnecessary animations that delay user (slow loading spinner)
- ❌ Confusing animations (what does this communicate?)

---

### Form Design Best Practices

**Layout:**
- **Single column** (easier to scan, mobile-friendly)
- **Logical order** (personal info → contact → preferences)
- **Group related fields** (visual grouping or fieldsets)

**Labels:**
- **Above field** (not placeholder text - accessibility issue)
- **Clear and specific** ("Email" not "Your email address goes here")
- **Required indicators** (asterisk or "(required)" text)

**Validation:**
- **Inline validation** (after field loses focus, not while typing)
- **Clear error messages** ("Email must include @" not "Invalid")
- **Success indicators** (green checkmark when valid)

**Reduce Friction:**
- **Autofocus first field** (user can start typing immediately)
- **Tab order** (keyboard users can navigate logically)
- **Smart defaults** (country based on IP, current date for date picker)
- **Autocomplete** (leverage browser autocomplete for common fields)

**Example: Good Form**
```
Email *
[________________________]
✓ Looks good

Password *
[________________________]
Must be at least 8 characters

Confirm Password *
[________________________]
⚠️ Passwords don't match

Country
[United States    ▼]

[Create Account]
```

---

## Visual Design Integration

### Purpose
Make interface not just functional, but aesthetically pleasing and on-brand.

---

### Design System Components

**What is a Design System:**
Collection of reusable components and guidelines that ensure consistency across product.

**Core Components:**
- **Colors:** Primary, secondary, grays, semantic (success, warning, error, info)
- **Typography:** Font families, sizes, weights, line heights
- **Spacing:** Consistent padding/margins (4px, 8px, 16px, 24px, 32px...)
- **Components:** Buttons, forms, cards, modals, tables, navigation
- **Icons:** Consistent style (outline, filled, size)

---

### Color System

**Structure:**
```
Primary: Main brand color (CTAs, links, focus states)
Secondary: Supporting color (accents, highlights)
Grays: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900 (text, backgrounds, borders)
Semantic:
  - Success: Green (#22c55e)
  - Warning: Yellow (#f59e0b)
  - Error: Red (#ef4444)
  - Info: Blue (#3b82f6)
```

**Usage:**
- **Text:** Gray-900 (dark) on white, white on Gray-900 (high contrast)
- **Backgrounds:** White, Gray-50, Gray-100 (subtle hierarchy)
- **Borders:** Gray-200, Gray-300 (subtle dividers)
- **CTAs:** Primary color (draws attention)
- **Disabled:** Gray-400 (clearly not interactive)

**Accessibility:**
- **Contrast ratio:** 4.5:1 minimum for text (WCAG AA)
- **Don't rely on color alone:** Use icons or text in addition to color

---

### Typography Hierarchy

**Structure:**
```
Headings:
- H1: 36px, Bold (page title)
- H2: 30px, Bold (section title)
- H3: 24px, Bold (subsection title)
- H4: 20px, Semibold (card title)
- H5: 18px, Semibold (small section)

Body:
- Large: 18px (intro paragraphs)
- Base: 16px (default body text)
- Small: 14px (captions, labels)
- Tiny: 12px (helper text, disclaimers)

Line Height:
- Headings: 1.2-1.3 (tight)
- Body: 1.5-1.7 (readable)
```

**Best Practices:**
- **Max 2 typefaces:** One for headings, one for body (or same for both)
- **Limited weights:** Regular and Bold (maybe Semibold)
- **Readable line length:** 50-75 characters per line
- **Sufficient spacing:** 1.5-1.7 line height for body text

---

### Spacing & Layout

**Spacing Scale (8px base):**
```
4px   (xs)  - Tiny gaps
8px   (sm)  - Small gaps
16px  (md)  - Default gaps
24px  (lg)  - Section spacing
32px  (xl)  - Large section spacing
48px  (2xl) - Very large spacing
64px  (3xl) - Hero section spacing
```

**Layout Grid:**
- **12-column grid** (flexible for different layouts)
- **Gutter:** 16-24px (space between columns)
- **Margin:** 16-32px (space on edges)
- **Max width:** 1280-1440px (prevent line length from getting too long)

---

### Component Library

**Common Components:**

**Button:**
- Primary (filled, brand color)
- Secondary (outline, subtle)
- Ghost (text only, minimal)
- Sizes: sm, md, lg
- States: default, hover, active, focus, disabled, loading

**Input:**
- Text input
- Number input
- Select dropdown
- Checkbox
- Radio button
- Toggle switch
- Textarea
- States: default, hover, focus, disabled, error, success

**Card:**
- Container for grouped content
- Optional: header, footer, hover state

**Modal:**
- Overlay background
- Centered content box
- Close button
- Focus trap (keyboard users can't tab outside)

**Table:**
- Header row (bold, background)
- Body rows (zebra striping optional)
- Sortable columns
- Pagination (if many rows)

---

## Usability Testing

### Purpose
Validate designs with real users before investing in development.

---

### Test Planning

**When to Test:**
- After wireframes (validate structure and flow)
- After prototypes (validate visual design and interactions)
- After development (validate implementation)

**How Many Users:**
- **5 users:** Catches ~85% of usability issues
- **Diminishing returns:** 5 users > 1 user, but 20 users ≠ 4x better than 5

**Recruitment:**
- **Target audience:** Test with actual users (not colleagues or family)
- **Screener questions:** Ensure they match your personas

---

### Task-Based Testing

**Structure:**
1. **Introduction (5 mins):**
   - Thanks for participating
   - We're testing the design, not you (no wrong answers)
   - Think aloud (say what you're thinking)
   - No judgment, just learning

2. **Tasks (30-40 mins):**
   - Give one task at a time
   - Observe, don't help (unless completely stuck)
   - Note where they struggle
   - Ask follow-up questions ("Why did you click there?")

3. **Wrap-Up (10 mins):**
   - Overall impressions
   - What was confusing?
   - What worked well?
   - Anything else we should know?

**Example Tasks:**
```
Task 1: You want to create an account. Show me how you'd do that.
Task 2: You've created an account. Now add your first workout. Walk me through it.
Task 3: It's been a week. You want to see how your training is going. Show me where you'd look.
Task 4: You want to connect your Garmin device. How would you do that?
```

---

### Think-Aloud Protocol

**What:** Ask users to verbalize their thoughts as they complete tasks.

**Why:** Reveals mental model, expectations, confusion in real-time.

**Prompt:**
- "What are you thinking?"
- "What are you looking for?"
- "Why did you click that?"

**Example:**
```
User: "Okay, I'm on the homepage. I see... Hmm, there's a lot of text here. [scrolls] I'm looking for a button to sign up. Oh, here it is - 'Get Started'. I'll click that."

[Clicks, new page loads]

User: "Okay, now it's asking for my email. I'll put that in. [types] Now password... wait, it says it needs to be 8 characters. I wish it told me that before I started typing. [types longer password] Okay, submit..."

[Insight: Users want password requirements shown upfront, not after they start typing]
```

---

### Observation & Note-Taking

**What to Note:**
- **Where they hesitate** (confusion point)
- **What they misclick** (UI not clear)
- **What they say** (especially frustration or delight)
- **Task success** (did they complete it?)
- **Time to complete** (was it efficient?)

**Rating Scale:**
- **Success:** Completed without help
- **Partial:** Completed with hints
- **Failure:** Couldn't complete

---

### Insight Synthesis

**After Testing:**
1. **List all issues** (things that didn't work)
2. **Categorize** (navigation, content, layout, interaction)
3. **Prioritize** (severity: blocker, major, minor)
4. **Identify patterns** (multiple users struggled with same thing)

**Prioritization:**
- **Critical:** Prevents task completion (fix immediately)
- **High:** Causes significant frustration (fix before launch)
- **Medium:** Minor annoyance (fix if time allows)
- **Low:** Nice-to-have improvement (backlog)

**Example:**
```
Issue: 3 out of 5 users couldn't find the "Connect Garmin" button
Severity: High (primary feature, but not blocking other use)
Root Cause: Button is in Settings, but users expected it on Dashboard
Solution: Add "Connect Garmin" CTA to Dashboard
```

---

## Accessibility in Design

### Purpose
Ensure product is usable by people with disabilities (visual, auditory, motor, cognitive).

---

### WCAG 2.1 AA Compliance

**What is WCAG:**
Web Content Accessibility Guidelines - standard for web accessibility.

**AA Level:** Target for most products (AAA is stricter, but harder to achieve).

---

### Color Contrast

**Requirements:**
- **Text:** 4.5:1 contrast ratio (normal text)
- **Large text:** 3:1 contrast ratio (18px+ or 14px+ bold)
- **UI components:** 3:1 contrast ratio (buttons, form borders)

**Tools:**
- WebAIM Contrast Checker
- Figma plugins (Stark, A11y Color Contrast)

**Example:**
```
✅ Good: Gray-900 (#171717) on White (#FFFFFF) = 17:1 ratio
✅ Good: Primary Blue (#2563eb) on White = 7:1 ratio
❌ Bad: Gray-400 (#9ca3af) on White = 2.8:1 ratio (too low)
```

---

### Keyboard Navigation

**Requirements:**
- **All functionality keyboard accessible** (no mouse required)
- **Visible focus indicators** (outline or highlight on focused element)
- **Logical tab order** (top to bottom, left to right)
- **Skip links** (skip navigation on long pages)

**Testing:**
- Use `Tab` key to navigate (should highlight interactive elements)
- Use `Enter` or `Space` to activate (buttons, links)
- Use arrow keys in dropdowns/radios
- Can you complete all tasks without a mouse?

---

### Screen Reader Considerations

**Requirements:**
- **Alt text for images** (describe content and function)
- **Labels for form fields** (programmatically associated)
- **Heading hierarchy** (H1 → H2 → H3, don't skip levels)
- **ARIA labels** (for icon buttons, dynamic content)
- **Semantic HTML** (use `<button>` not `<div onclick>`)

**Example:**
```html
<!-- ❌ Bad: No alt text -->
<img src="chart.png">

<!-- ✅ Good: Descriptive alt text -->
<img src="chart.png" alt="Bar chart showing 40% increase in sign-ups from January to March">

<!-- ❌ Bad: No label association -->
<label>Email</label>
<input type="email">

<!-- ✅ Good: Label programmatically associated -->
<label for="email">Email</label>
<input type="email" id="email">

<!-- ❌ Bad: Div styled as button -->
<div onclick="submit()">Submit</div>

<!-- ✅ Good: Actual button element -->
<button onclick="submit()">Submit</button>
```

---

### Touch Target Sizing

**Requirement:**
- **Minimum 44x44px** (WCAG AA)
- **Spacing:** 8px between touch targets (prevent mis-taps)

**Why:** People with motor impairments (or just using mobile) need larger targets.

**Example:**
```
❌ Bad: 24x24px icon button (too small)
✅ Good: 24x24px icon with 44x44px clickable area (padding)
```

---

## Design Handoff to Development

### Purpose
Provide developers with everything they need to implement designs accurately.

---

### Component Specifications

**For Each Component:**
- **Visual specs:** Size, color, typography, spacing (Figma provides this automatically)
- **Interaction states:** Default, hover, active, focus, disabled, loading, error, success
- **Responsive behavior:** How does it adapt to mobile/tablet/desktop?
- **Edge cases:** Empty state, long text, many items, loading state, error state

**Example: Button Spec**
```
Primary Button
- Size: Height 44px, Padding 16px horizontal
- Background: Primary-600 (#2563eb)
- Text: White, 16px, Semibold
- Border radius: 8px

States:
- Hover: Background Primary-700, cursor pointer
- Active: Background Primary-800, scale 0.98
- Focus: Outline 2px Primary-500 with 2px offset
- Disabled: Background Gray-300, Text Gray-500, cursor not-allowed
- Loading: Spinner icon + "Loading..." text, disabled state

Responsive:
- Mobile: Full width (100%)
- Desktop: Auto width (fit content)
```

---

### Figma Developer Handoff

**Features to Use:**
- **Inspect panel:** Developers can see exact CSS values (size, color, spacing)
- **Export assets:** Icons, images at @1x, @2x, @3x
- **Prototyping:** Show interaction flows (what happens when they click)
- **Comments:** Annotate special cases (not obvious from visual)

**Best Practices:**
- ✅ Use components (ensures consistency)
- ✅ Use Auto Layout (shows responsive behavior)
- ✅ Name layers clearly ("button-primary" not "Rectangle 45")
- ✅ Organize with frames (group related screens)
- ✅ Document edge cases (add example screens)

---

### Design System Documentation

**What to Document:**
- **Component guidelines:** When to use each component
- **Color usage:** Which colors for what purpose
- **Typography scale:** Which size for headings, body, captions
- **Spacing system:** Consistent padding/margin values
- **Icon library:** Available icons and how to use them
- **Code snippets:** Copy-paste component code (if available)

---

## Design Critique Framework

### Purpose
Evaluate designs objectively (not based on personal preference).

---

### Key Questions

**Does it solve the user's problem?**
- Does this design help users achieve their goal?
- Is it solving the right problem (not just looking nice)?

**Is the interaction obvious/intuitive?**
- Will users understand what to do?
- Is there clear affordance (buttons look clickable, inputs look typeable)?

**What friction points exist?**
- Where will users hesitate or get confused?
- Is there unnecessary complexity?

**How does it handle errors?**
- What happens when user makes a mistake?
- Are error messages clear and helpful?

**Is it accessible?**
- Color contrast sufficient?
- Keyboard navigable?
- Screen reader friendly?

**What edge cases are missing?**
- Empty state (no data yet)?
- Loading state (data fetching)?
- Error state (data failed to load)?
- Too much data (pagination needed)?
- Too little data (encourage action)?

---

## Critical Design Rules

### User Research
- ✅ Talk to users before designing (assumptions are dangerous)
- ✅ Ask open-ended questions (not leading questions)
- ✅ Observe behavior, not just stated preferences (people say one thing, do another)
- ❌ Don't skip user research (even quick interviews help)
- ❌ Don't design for yourself (you're not the user)

### Information Architecture
- ✅ Organize for users (not your internal org chart)
- ✅ Use clear labels (not jargon or clever terms)
- ✅ Test navigation with card sorting or tree testing
- ❌ Don't bury important content (< 3 clicks deep)

### Wireframing & Prototyping
- ✅ Wireframe before high-fidelity design (faster iteration)
- ✅ Prototype before development (catch issues early)
- ✅ Test with users early and often
- ❌ Don't pixel-polish too early (wireframes are for structure)

### Interaction Design
- ✅ Design all interaction states (hover, active, focus, disabled, loading, error, success)
- ✅ Provide feedback for all actions (user knows system received input)
- ✅ Use micro-interactions purposefully (not gratuitous animation)
- ❌ Don't make users guess (clear affordances)

### Accessibility
- ✅ WCAG 2.1 AA minimum (not optional)
- ✅ Color contrast 4.5:1 for text
- ✅ Keyboard navigation for all functionality
- ✅ Touch targets minimum 44x44px
- ❌ Don't rely on color alone (use icons or text)
- ❌ Don't skip accessibility (it's a requirement, not nice-to-have)

### Testing
- ✅ Test early and often (wireframes, prototypes, implementation)
- ✅ Test with real users (not colleagues or family)
- ✅ Ask users to think aloud (reveals mental model)
- ✅ Observe, don't help (learn where they struggle)
- ❌ Don't assume you know users (test validates or invalidates assumptions)

---

**You're designing for users, not yourself. Research informs design. Testing validates design. Accessibility is required. Iterate based on feedback. Design is a process, not an event.**
