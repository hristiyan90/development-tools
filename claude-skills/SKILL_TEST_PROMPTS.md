# Skill Activation Test Prompts

Use these prompts to verify your skills are working. Open a new Claude Code session and try each one.

## Software Development Skills

### nextjs-patterns
```
"What's the best way to handle authentication in Next.js 14 with Server Components?"
```
**Expected**: Should reference Server Components, Server Actions, middleware patterns

### supabase-mastery
```
"How do I set up Row Level Security for a multi-tenant app in Supabase?"
```
**Expected**: Should provide RLS policy examples, auth patterns

### indie-hacker
```
"I want to launch a SaaS in 4 weeks. What should I focus on?"
```
**Expected**: Should mention MVP principles, tech stack recommendations, launch tactics

### database-design
```
"How should I design a schema for user authentication with social logins?"
```
**Expected**: Should provide schema examples, indexing strategies, migration patterns

### api-design
```
"What's the correct HTTP status code for validation errors in my REST API?"
```
**Expected**: Should reference 422 Unprocessable Entity, error response patterns

### accessibility
```
"Do I need to add ARIA labels to my custom dropdown menu?"
```
**Expected**: Should reference ARIA patterns, keyboard navigation, role="menu"

---

## Creative Tools Skills

### idea-validator
```
"Should I build a meal planning app for busy parents? Market seems crowded."
```
**Expected**: Should provide BUILD/REFINE/SKIP verdict, competitive analysis, monetization reality check

### idea-generator
```
"Help me find a SaaS idea in the fitness space that's underserved."
```
**Expected**: Should analyze market gaps, provide specific validated ideas

### launch-planner
```
"I want to launch an MVP in 2 weeks. How do I scope it?"
```
**Expected**: Should reference Core Loop Test, 1-Week Feature Test, anti-feature-creep

### design-guide
```
"What color contrast ratio do I need for text accessibility?"
```
**Expected**: Should reference WCAG standards, 4.5:1 for normal text

### roadmap-builder
```
"I have 10 feature requests. How do I prioritize them?"
```
**Expected**: Should reference RICE framework, impact/effort matrix

---

## Business Management Skills

### business-management-core
```
"What pricing strategy should I use for a B2B SaaS product?"
```
**Expected**: Should cover value-based pricing, tiering, anchoring

### marketing-writer
```
"Write a headline for a landing page selling a productivity app."
```
**Expected**: Should use frameworks like PAS, AIDA, provide multiple options

### sales-strategy
```
"How do I handle the objection 'your product is too expensive'?"
```
**Expected**: Should provide objection handling frameworks, reframing techniques

### marketing-strategy
```
"What's the best marketing channel for launching a developer tool?"
```
**Expected**: Should analyze channels, provide tactics for dev audiences

### product-development
```
"How do I know if I've achieved product-market fit?"
```
**Expected**: Should reference PMF signals, retention curves, customer behavior

---

## Video Production Skills

### video-production-core
```
"What equipment do I need for a professional interview shoot?"
```
**Expected**: Should list camera, lighting, audio essentials

### creative-direction
```
"How do I structure a 60-second brand story video?"
```
**Expected**: Should reference 3-act structure, storytelling techniques

### production-workflow
```
"What should be on my pre-production checklist?"
```
**Expected**: Should cover location scouting, shot lists, crew coordination

### post-production
```
"What's the workflow for color grading in DaVinci Resolve?"
```
**Expected**: Should outline editing workflow, color grading steps

---

## Endurance Training Skills

### endurance-training-core
```
"How do I structure a 12-week marathon training plan?"
```
**Expected**: Should reference periodization, build phases, taper

### training-science
```
"What's the difference between VO2 max and lactate threshold training?"
```
**Expected**: Should explain energy systems, training adaptations

### performance-analysis
```
"How do I interpret my Training Stress Score (TSS)?"
```
**Expected**: Should explain CTL, ATL, TSB metrics

### nutrition-athletes
```
"What should I eat 3 hours before a half marathon?"
```
**Expected**: Should provide carb targets (g/kg), specific food examples

---

## Domain Expertise Skills

### eastern-wisdom
```
"I'm anxious about a big decision. What would Buddhist philosophy say?"
```
**Expected**: Should reference impermanence, non-attachment, mindfulness practices

---

## Quick Multi-Skill Test

Try this prompt that should activate multiple skills:

```
"I want to build and launch a Next.js SaaS app with Supabase authentication,
validate the idea first, then create a 2-week MVP plan with proper accessibility."
```

**Should activate**:
- idea-validator (validate the idea)
- launch-planner (2-week MVP)
- nextjs-patterns (Next.js)
- supabase-mastery (Supabase auth)
- accessibility (proper a11y)

---

## Testing Instructions

### Method 1: New Terminal Session
```bash
# Open new terminal
claude

# Paste any test prompt above
# Observe if Claude demonstrates expertise from the skill
```

### Method 2: Test in Existing Session
Just ask the questions naturally - skills should activate automatically.

### What to Look For

✅ **Skill is working** if response includes:
- Specific terminology from the skill
- Frameworks/patterns from the skill content
- Depth beyond general knowledge
- Examples/code snippets from the skill

❌ **Skill may not be loaded** if response is:
- Generic/surface-level
- Missing key frameworks from skill
- Claude says "I don't have specific expertise in..."

### Troubleshooting

If a skill doesn't activate:

1. **Check file location**:
   ```bash
   ls -la ~/.claude/skills/
   # Should see directories like: idea-validator/, nextjs-patterns/, etc.

   ls -la ~/.claude/skills/idea-validator/
   # Should see: SKILL.md
   ```

2. **Check file format**:
   ```bash
   head -5 ~/.claude/skills/idea-validator/SKILL.md
   # Should see:
   # ---
   # name: idea-validator
   # description: ...
   # ---
   ```

3. **Try more specific prompt**:
   - Instead of: "Help me with my API"
   - Try: "What HTTP status codes should I use for my REST API errors?"

4. **Restart Claude Code**:
   - Exit current session
   - Start new terminal session
   - Try again

---

## Expected Skill Count

You should have **25 skills** total:

```bash
ls ~/.claude/skills/ | wc -l
# Should output: 25
```

List all skills:
```bash
ls ~/.claude/skills/
```

Should show:
- accessibility
- api-design
- business-management-core
- creative-direction
- database-design
- design-guide
- eastern-wisdom
- endurance-training-core
- idea-generator
- idea-validator
- indie-hacker
- launch-planner
- marketing-strategy
- marketing-writer
- nextjs-patterns
- nutrition-athletes
- performance-analysis
- post-production
- product-development
- production-workflow
- roadmap-builder
- sales-strategy
- supabase-mastery
- training-science
- video-production-core

---

## Quick Verification Commands

```bash
# Count skills
ls ~/.claude/skills/ | wc -l

# Verify each has SKILL.md
for dir in ~/.claude/skills/*/; do
  if [ ! -f "${dir}SKILL.md" ]; then
    echo "Missing SKILL.md in: $dir"
  fi
done

# Check frontmatter format
for file in ~/.claude/skills/*/SKILL.md; do
  if ! head -1 "$file" | grep -q "^---$"; then
    echo "Invalid frontmatter in: $file"
  fi
done
```

If all checks pass, your skills are properly configured! 🎉
