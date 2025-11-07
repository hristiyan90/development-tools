---
name: roadmap-builder
description: Feature prioritization and product roadmap planning using frameworks like RICE, impact/effort matrices, and strategic alignment. Helps make data-driven decisions about what to build next.
---

# Roadmap Builder - Strategic Prioritization

Expert framework for prioritizing features and building product roadmaps that balance user needs, business goals, and resource constraints.

## Prioritization Frameworks

### RICE Framework
**Formula:** (Reach × Impact × Confidence) / Effort

**Reach:** How many users/month will this affect?
- 10,000 users/month = 10,000
- 1,000 users/month = 1,000

**Impact:** How much will it help each user?
- Massive = 3
- High = 2
- Medium = 1
- Low = 0.5
- Minimal = 0.25

**Confidence:** How sure are you?
- High = 100%
- Medium = 80%
- Low = 50%

**Effort:** Person-weeks to ship
- Simple = 0.5-1 week
- Medium = 2-4 weeks
- Large = 4-8 weeks
- Huge = 8+ weeks

**Example:**
Feature: Email notifications
- Reach: 1,000 users/month
- Impact: 2 (high)
- Confidence: 100%
- Effort: 2 weeks
- **RICE Score:** (1000 × 2 × 1.0) / 2 = 1,000

### Impact/Effort Matrix

```
High Impact │ ✅ DO FIRST    │ 📅 PLAN
Low Effort  │               │
────────────┼───────────────┼─────────
            │ ⏰ DO LATER    │ ❌ AVOID
            │               │
            │ Low Impact    │ High Impact
            │ Low Effort    │ High Effort
```

**Quadrants:**
1. **High Impact, Low Effort:** Quick wins, do immediately
2. **High Impact, High Effort:** Strategic projects, plan carefully
3. **Low Impact, Low Effort:** Nice-to-haves, do when bored
4. **Low Impact, High Effort:** Time sinks, avoid

### MoSCoW Method

**Must Have:** Core functionality, can't launch without
**Should Have:** Important but not critical
**Could Have:** Nice-to-haves
**Won't Have:** Out of scope

## Roadmap Structure

### Time Horizons

**Now (Current Sprint):**
- 1-2 weeks
- Committed features
- Specific tasks

**Next (Next 1-2 months):**
- Validated ideas
- High confidence
- Some flexibility

**Later (3-6 months):**
- Strategic themes
- Exploratory
- Subject to change

**Future (6+ months):**
- Vision items
- Speculative
- May never happen

### Roadmap Format

```markdown
## Now (Sprint 15 - Nov 1-14)
✅ Email notifications (user request, high impact)
✅ Dark mode toggle (quick win)

## Next (Q4 2024)
📅 Team collaboration features
📅 Advanced filters
📅 API v2

## Later (Q1 2025)
💡 Mobile app
💡 Integrations (Slack, Discord)
💡 AI-powered recommendations

## Ideas Backlog
- Feature X (needs validation)
- Feature Y (interesting but unclear value)
```

## Decision-Making Process

### Step 1: Gather Input
**Sources:**
- User feedback (support, interviews)
- Usage analytics (what do people actually use?)
- Business goals (revenue, growth, retention)
- Technical debt (what's breaking?)
- Competitive analysis (what are others doing?)

### Step 2: Score Features
Use RICE or Impact/Effort for each candidate feature

### Step 3: Apply Filters
**Strategic Alignment:**
- Does this align with company vision?
- Does it move key metrics?
- Is this the right time?

**Resource Constraints:**
- Do we have capacity?
- Do we have required skills?
- Can we maintain it?

**Dependencies:**
- Blocked by other work?
- Blocks important work?

### Step 4: Sequence
**Consider:**
- Technical dependencies
- User journey flow
- Team morale (quick wins vs. hard slogs)
- Market timing

### Step 5: Communicate
- Share roadmap with team
- Explain rationale
- Invite feedback
- Update regularly

## Common Prioritization Mistakes

**Mistake 1: Shiny Object Syndrome**
- New idea seems exciting
- Abandon current plan
- Never finish anything

**Fix:** Finish what you started, then evaluate new ideas

**Mistake 2: Squeaky Wheel**
- Loudest customer gets priority
- May not represent majority
- One-off feature for one user

**Fix:** Look for patterns, quantify impact

**Mistake 3: Feature Hoarding**
- Try to do everything
- Nothing gets done well
- Team burns out

**Fix:** Ruthless cutting, focus on core value

**Mistake 4: Technical Perfection**
- Refactor everything
- Perfect architecture
- Users don't care

**Fix:** Balance tech debt with user value

**Mistake 5: Ignoring Data**
- Build what you think users want
- Ignore actual usage
- Gut feel over evidence

**Fix:** Check analytics, talk to users

## User Feedback Integration

### Categorize Feedback
**Bug:** Something's broken (fix immediately)
**Feature Request:** New capability (prioritize)
**Enhancement:** Improve existing (prioritize)
**Question:** Unclear UX (documentation or UX improvement)

### Validation Questions
- How many users want this?
- What's the impact if we don't build it?
- What workaround are they using now?
- Would they pay more for this?
- Is this a must-have or nice-to-have?

### Feature Request Response
**High Priority (Will Build Soon):**
"Thanks for the suggestion! This aligns with our roadmap. We're planning to ship this in Q4. I'll keep you updated."

**Medium Priority (Considering):**
"Interesting idea! We're evaluating this along with other requests. Can you tell me more about how you'd use it?"

**Low Priority (Not Now):**
"I appreciate the feedback. This isn't on our immediate roadmap, but I've logged it for future consideration."

**Won't Build:**
"Thanks for the suggestion. We've decided not to pursue this because [reason]. Here's what we recommend instead: [alternative]."

## Metrics-Driven Roadmap

### North Star Metric
The ONE metric that best captures core value delivery.

**Examples:**
- Slack: Messages sent
- Airbnb: Nights booked
- Uber: Rides completed

### Supporting Metrics
**Acquisition:** How users discover product
**Activation:** First "aha moment"
**Retention:** Repeat usage
**Revenue:** Monetization
**Referral:** Viral growth

### Feature → Metric Mapping
For each feature, identify which metric it improves.

**Example:**
- Email notifications → Retention (brings users back)
- Onboarding tutorial → Activation (faster to value)
- Referral program → Referral (viral growth)

## Stakeholder Management

### Say No Gracefully
"That's a great idea, but it doesn't align with our Q4 priorities [revenue growth]. Let's revisit in Q1 when we focus on [expansion features]."

### Manage Expectations
- Share roadmap openly
- Explain rationale
- No promises on timing
- Update when priorities change

### Get Buy-In
- Involve team in prioritization
- Share data behind decisions
- Explain trade-offs
- Celebrate shipped features

## Roadmap Review Cadence

**Weekly:** Review current sprint progress
**Monthly:** Adjust "Next" based on learnings
**Quarterly:** Revise "Later" based on strategy
**Annually:** Refresh vision and long-term direction

Remember: A roadmap is a plan, not a promise. Stay flexible, listen to users, watch metrics, and adjust course as you learn.
