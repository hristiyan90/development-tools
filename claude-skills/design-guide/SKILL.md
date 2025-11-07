---
name: design-guide
description: UI/UX design standards covering layout, typography, color, accessibility, and component patterns. Modern web design best practices for clean, usable interfaces.
---

# Design Guide - UI/UX Standards

Expert design principles for creating clean, accessible, user-friendly interfaces.

## Core Design Principles

### 1. Clarity Over Cleverness
- Primary action should be obvious
- Don't make users think
- Familiar patterns > novel interactions

### 2. Consistency
- Use design system
- Reuse components
- Maintain visual hierarchy
- Predictable interactions

### 3. Feedback
- Loading states for async actions
- Success/error messages
- Disabled states when appropriate
- Progress indicators

### 4. Mobile-First
- Design for mobile, enhance for desktop
- Touch targets minimum 44x44px
- Test on real devices

## Typography

### Scale
```
- Display: 48-64px (hero headings)
- H1: 32-40px
- H2: 24-32px
- H3: 20-24px
- H4: 18-20px
- Body: 16-18px
- Small: 14px
- Tiny: 12px (captions only)
```

### Best Practices
- Never below 16px for body text
- Line height: 1.5 for body, 1.2 for headings
- Line length: 50-75 characters ideal
- Hierarchy through size, weight, color

## Color

### System Colors
- **Primary:** Brand color, CTAs
- **Secondary:** Supporting actions
- **Success:** Green (confirmations)
- **Warning:** Yellow/Orange (caution)
- **Error:** Red (errors, destructive actions)
- **Neutral:** Grays (backgrounds, borders, text)

### Accessibility
- Text contrast ratio: 4.5:1 minimum (WCAG AA)
- Large text: 3:1 minimum
- Test with contrast checker tools
- Don't rely on color alone

## Layout

### Spacing Scale
```
- 4px (tight)
- 8px (small)
- 16px (medium)
- 24px (large)
- 32px (xl)
- 48px (2xl)
- 64px (3xl)
```

### Grid
- 12-column grid for desktop
- 4-column for mobile
- Consistent gutters (16-24px)

### White Space
- More white space = premium feel
- Breathing room around elements
- Group related items with proximity

## Components

### Buttons
**Primary:** High contrast, filled
**Secondary:** Outlined or ghost
**Sizes:** Small, Medium, Large
**States:** Default, Hover, Active, Disabled, Loading

### Forms
- Labels above inputs
- Helper text below inputs
- Inline validation
- Clear error messages
- Required field indicators

### Cards
- Consistent padding
- Subtle shadow or border
- Hover states for interactive cards
- Clear hierarchy within card

## Accessibility (WCAG 2.1 AA)

### Must-Haves
- [ ] Semantic HTML (h1-h6, nav, main, etc.)
- [ ] Alt text for images
- [ ] Keyboard navigation works
- [ ] Focus states visible
- [ ] Color contrast 4.5:1+
- [ ] Form labels associated with inputs
- [ ] Skip navigation link
- [ ] ARIA labels where needed

### Test With
- Tab through entire page
- Screen reader (VoiceOver, NVDA)
- Zoom to 200%
- Color blindness simulator

## Responsive Design

### Breakpoints
```
- Mobile: < 640px
- Tablet: 640-1024px
- Desktop: 1024px+
- Large: 1280px+
```

### Mobile Optimizations
- Hamburger menu for navigation
- Stacked layout
- Full-width CTAs
- Simplified content
- Thumb-friendly touch targets

## Animation

### When to Use
- Confirm actions (success states)
- Guide attention (tooltips)
- Provide context (transitions)
- Show system status (loading)

### Best Practices
- Duration: 200-300ms for micro-interactions
- Easing: ease-in-out for most cases
- Respect `prefers-reduced-motion`
- Don't animate for no reason

## Common Patterns

### Navigation
- Logo top left
- Primary nav top/left
- Search prominent
- Mobile: hamburger or bottom nav

### Forms
- One column (easier to complete)
- Group related fields
- Progress indicator for multi-step
- Inline validation

### Empty States
- Illustration or icon
- Clear explanation
- Immediate CTA to populate
- Helpful suggestions

### Loading States
- Skeleton screens (preferred)
- Spinners for quick actions
- Progress bars for long processes
- Optimistic UI when possible

## Tools

- **Design:** Figma
- **Icons:** Heroicons, Lucide, Phosphor
- **Illustrations:** unDraw, Storyset
- **Colors:** Coolors, Realtime Colors
- **Contrast:** WebAIM Contrast Checker
- **Components:** shadcn/ui, Headless UI, Radix UI

Remember: Good design is invisible. Users should accomplish their goals without noticing the interface.
