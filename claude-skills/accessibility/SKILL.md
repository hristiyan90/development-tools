---
name: accessibility
description: Web accessibility (a11y) expert covering WCAG 2.1 AA/AAA compliance, screen reader optimization, keyboard navigation, ARIA patterns, color contrast, semantic HTML, and inclusive design for users with disabilities.
---

# Web Accessibility Expert

Build inclusive web experiences that work for everyone, including users with visual, auditory, motor, and cognitive disabilities.

## Core Principles (POUR)

### Perceivable
Users must be able to perceive the information being presented.

### Operable
Users must be able to operate the interface.

### Understandable
Users must be able to understand the information and interface.

### Robust
Content must be robust enough to work with current and future technologies.

## Semantic HTML

### Always Use Proper Elements
```html
<!-- Good -->
<button onClick={handleClick}>Submit</button>
<a href="/about">About</a>
<nav>...</nav>
<main>...</main>
<article>...</article>

<!-- Bad -->
<div onClick={handleClick}>Submit</div>
<span onClick={navigate}>About</span>
<div><!-- navigation --></div>
```

### Document Structure
```html
<header>
  <nav aria-label="Main navigation">
    <ul>
      <li><a href="/">Home</a></li>
      <li><a href="/about">About</a></li>
    </ul>
  </nav>
</header>

<main id="main-content">
  <h1>Page Title</h1>

  <section aria-labelledby="section-1">
    <h2 id="section-1">Section Title</h2>
    <!-- content -->
  </section>

  <section aria-labelledby="section-2">
    <h2 id="section-2">Another Section</h2>
    <!-- content -->
  </section>
</main>

<footer>
  <nav aria-label="Footer navigation">
    <!-- links -->
  </nav>
</footer>
```

### Heading Hierarchy
```html
<!-- Good -->
<h1>Page Title</h1>
  <h2>Section</h2>
    <h3>Subsection</h3>
    <h3>Subsection</h3>
  <h2>Another Section</h2>

<!-- Bad - skipping levels -->
<h1>Page Title</h1>
  <h3>Section</h3> ❌
```

## Keyboard Navigation

### Tab Order
- All interactive elements must be keyboard accessible
- Tab order should follow visual reading order
- Use `tabindex="0"` to add element to natural tab order
- Use `tabindex="-1"` to remove from tab order (but still focusable programmatically)
- Never use `tabindex > 0` (breaks natural order)

### Focus Management
```jsx
// Skip to main content link
<a href="#main-content" className="skip-link">
  Skip to main content
</a>

// Focus trap in modal
useEffect(() => {
  if (isOpen) {
    const focusableElements = modal.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    const firstElement = focusableElements[0];
    const lastElement = focusableElements[focusableElements.length - 1];

    firstElement.focus();

    const handleTab = (e) => {
      if (e.key === 'Tab') {
        if (e.shiftKey && document.activeElement === firstElement) {
          e.preventDefault();
          lastElement.focus();
        } else if (!e.shiftKey && document.activeElement === lastElement) {
          e.preventDefault();
          firstElement.focus();
        }
      }
    };

    modal.addEventListener('keydown', handleTab);
    return () => modal.removeEventListener('keydown', handleTab);
  }
}, [isOpen]);
```

### Keyboard Shortcuts
```jsx
// ESC to close modal
useEffect(() => {
  const handleEscape = (e) => {
    if (e.key === 'Escape') closeModal();
  };

  if (isOpen) {
    document.addEventListener('keydown', handleEscape);
    return () => document.removeEventListener('keydown', handleEscape);
  }
}, [isOpen]);

// Arrow keys for menu navigation
const handleKeyDown = (e) => {
  switch(e.key) {
    case 'ArrowDown':
      e.preventDefault();
      focusNextItem();
      break;
    case 'ArrowUp':
      e.preventDefault();
      focusPreviousItem();
      break;
    case 'Home':
      e.preventDefault();
      focusFirstItem();
      break;
    case 'End':
      e.preventDefault();
      focusLastItem();
      break;
  }
};
```

## ARIA Patterns

### Buttons
```jsx
<button
  onClick={handleClick}
  aria-label="Close dialog"
  aria-pressed={isPressed}  // For toggle buttons
  aria-expanded={isExpanded}  // For expand/collapse
  disabled={isDisabled}  // Automatically sets aria-disabled
>
  <CloseIcon aria-hidden="true" />
</button>
```

### Links
```jsx
<a href="/profile" aria-current="page">Profile</a>
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
  External Link
  <span className="sr-only">(opens in new tab)</span>
</a>
```

### Forms
```jsx
<form>
  <label htmlFor="email">
    Email address
    <span aria-label="required">*</span>
  </label>
  <input
    id="email"
    type="email"
    required
    aria-required="true"
    aria-invalid={hasError}
    aria-describedby={hasError ? "email-error" : undefined}
  />
  {hasError && (
    <div id="email-error" role="alert" aria-live="polite">
      Please enter a valid email address
    </div>
  )}
</form>
```

### Modal Dialog
```jsx
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title"
  aria-describedby="dialog-description"
>
  <h2 id="dialog-title">Confirm Action</h2>
  <p id="dialog-description">
    Are you sure you want to delete this item?
  </p>
  <button onClick={handleConfirm}>Confirm</button>
  <button onClick={handleCancel}>Cancel</button>
</div>
```

### Dropdown Menu
```jsx
<button
  aria-haspopup="true"
  aria-expanded={isOpen}
  onClick={toggleMenu}
>
  Menu
</button>

{isOpen && (
  <ul role="menu">
    <li role="menuitem">
      <button onClick={action1}>Action 1</button>
    </li>
    <li role="menuitem">
      <button onClick={action2}>Action 2</button>
    </li>
  </ul>
)}
```

### Tabs
```jsx
<div role="tablist" aria-label="Settings tabs">
  <button
    role="tab"
    aria-selected={activeTab === 'general'}
    aria-controls="general-panel"
    id="general-tab"
    onClick={() => setActiveTab('general')}
  >
    General
  </button>
  <button
    role="tab"
    aria-selected={activeTab === 'privacy'}
    aria-controls="privacy-panel"
    id="privacy-tab"
    onClick={() => setActiveTab('privacy')}
  >
    Privacy
  </button>
</div>

<div
  role="tabpanel"
  id="general-panel"
  aria-labelledby="general-tab"
  hidden={activeTab !== 'general'}
>
  <!-- content -->
</div>
```

### Live Regions
```jsx
// Announce dynamic content changes
<div aria-live="polite" aria-atomic="true">
  {statusMessage}
</div>

// For urgent announcements (use sparingly)
<div aria-live="assertive" role="alert">
  {errorMessage}
</div>

// Loading state
<div aria-live="polite" aria-busy={isLoading}>
  {isLoading ? 'Loading...' : content}
</div>
```

## Images & Media

### Alt Text
```jsx
// Informative image
<img src="chart.png" alt="Sales increased 40% in Q4" />

// Decorative image
<img src="decorative.png" alt="" aria-hidden="true" />

// Complex image
<figure>
  <img src="complex-chart.png" alt="Quarterly revenue chart" />
  <figcaption>
    Detailed description: Revenue grew from $1M in Q1 to $2.5M in Q4...
  </figcaption>
</figure>

// Icon buttons
<button aria-label="Delete item">
  <TrashIcon aria-hidden="true" />
</button>
```

### Video
```html
<video controls>
  <source src="video.mp4" type="video/mp4" />
  <track kind="captions" src="captions.vtt" srclang="en" label="English" />
  <track kind="descriptions" src="descriptions.vtt" srclang="en" />
</video>
```

### Audio
```html
<audio controls>
  <source src="podcast.mp3" type="audio/mpeg" />
  <track kind="captions" src="transcript.vtt" srclang="en" />
  Your browser doesn't support audio.
</audio>
```

## Color & Contrast

### WCAG 2.1 Requirements

**Level AA (minimum)**
- Normal text (< 18pt): 4.5:1 contrast ratio
- Large text (≥ 18pt or ≥ 14pt bold): 3:1 contrast ratio
- UI components & graphics: 3:1 contrast ratio

**Level AAA (enhanced)**
- Normal text: 7:1 contrast ratio
- Large text: 4.5:1 contrast ratio

### Don't Rely on Color Alone
```jsx
// Bad - color only
<span style={{ color: 'red' }}>Error</span>
<span style={{ color: 'green' }}>Success</span>

// Good - color + icon + text
<span className="error">
  <ErrorIcon aria-hidden="true" />
  Error: Invalid input
</span>
<span className="success">
  <CheckIcon aria-hidden="true" />
  Success: Saved
</span>
```

### Focus Indicators
```css
/* Ensure visible focus indicator */
:focus {
  outline: 2px solid #0066cc;
  outline-offset: 2px;
}

/* Don't remove outline without replacement */
/* Bad */
:focus {
  outline: none; /* ❌ */
}

/* Good */
:focus {
  outline: none;
  box-shadow: 0 0 0 3px rgba(0, 102, 204, 0.5); /* ✅ */
}
```

## Screen Reader Considerations

### Visually Hidden but Screen Reader Accessible
```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

```jsx
<button>
  <TrashIcon aria-hidden="true" />
  <span className="sr-only">Delete item</span>
</button>
```

### Descriptive Link Text
```jsx
// Bad
<a href="/article">Click here</a>
<a href="/article">Read more</a>

// Good
<a href="/article">Read the full guide to accessibility</a>
<a href="/article">
  Understanding WCAG 2.1 Guidelines
  <span className="sr-only">(opens full article)</span>
</a>
```

### Table Accessibility
```html
<table>
  <caption>Quarterly Sales Results</caption>
  <thead>
    <tr>
      <th scope="col">Quarter</th>
      <th scope="col">Revenue</th>
      <th scope="col">Growth</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Q1</th>
      <td>$1.2M</td>
      <td>+15%</td>
    </tr>
  </tbody>
</table>
```

## Testing Tools

### Automated Testing
- **axe DevTools** (Chrome/Firefox extension)
- **WAVE** (WebAIM browser extension)
- **Lighthouse** (Chrome DevTools)
- **axe-core** (Jest/Playwright integration)

### Manual Testing
- **Keyboard navigation** (Tab, Shift+Tab, Enter, Space, Arrow keys, Esc)
- **Screen readers**:
  - NVDA (Windows, free)
  - JAWS (Windows, paid)
  - VoiceOver (Mac/iOS, built-in)
  - TalkBack (Android, built-in)
- **Zoom to 200%** (text should reflow, no horizontal scroll)
- **Color contrast checker** (WebAIM, Stark)
- **Browser reader mode** (Safari, Firefox)

### Testing Checklist
- [ ] Keyboard navigation works throughout
- [ ] Focus indicators are visible
- [ ] Screen reader announces content correctly
- [ ] Images have appropriate alt text
- [ ] Forms have labels and error messages
- [ ] Color contrast meets WCAG AA
- [ ] Headings follow logical hierarchy
- [ ] Skip links present
- [ ] Page works at 200% zoom
- [ ] No keyboard traps
- [ ] Dynamic content announced
- [ ] Modal focus management works
- [ ] All interactive elements accessible

## Common Mistakes

1. **Missing alt text** - Every image needs alt (even if empty for decorative)
2. **Poor heading hierarchy** - Don't skip levels
3. **Div/span buttons** - Use semantic <button> elements
4. **Missing form labels** - Every input needs a label
5. **No keyboard access** - All functionality must work with keyboard
6. **Removing focus outline** - Always provide visible alternative
7. **Color-only information** - Add text/icons for colorblind users
8. **Low contrast** - Check with tools, don't rely on eye
9. **Missing ARIA labels** - Icons, icon buttons need labels
10. **Keyboard traps** - Users must be able to navigate away

## React/Next.js Specific

### Next.js Image Component
```jsx
import Image from 'next/image'

<Image
  src="/photo.jpg"
  alt="Descriptive alt text"
  width={500}
  height={300}
/>
```

### React Testing Library
```jsx
import { render, screen } from '@testing-library/react'
import { axe, toHaveNoViolations } from 'jest-axe'

expect.extend(toHaveNoViolations)

test('should not have accessibility violations', async () => {
  const { container } = render(<MyComponent />)
  const results = await axe(container)
  expect(results).toHaveNoViolations()
})

test('button is accessible', () => {
  render(<DeleteButton />)
  const button = screen.getByRole('button', { name: /delete/i })
  expect(button).toBeInTheDocument()
})
```

---

**Key Principle**: Accessibility is not optional—it's a legal requirement (ADA, Section 508), ethical responsibility, and improves experience for everyone. Build it in from the start, not as an afterthought.
