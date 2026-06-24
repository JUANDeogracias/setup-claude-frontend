# Tailwind CSS Standards

## Philosophy

Build scalable and maintainable user interfaces.

Favor consistency over creativity.

Use design tokens and reusable patterns whenever possible.

---

# Class Organization

Order classes as follows:

1. Layout
2. Flex/Grid
3. Spacing
4. Sizing
5. Typography
6. Colors
7. Borders
8. Effects
9. Transitions
10. State Modifiers

Example:

flex items-center justify-between p-4 text-sm font-medium text-slate-900 border rounded-lg hover:bg-slate-50

---

# Responsive Design

Mobile-first by default.

Use breakpoints intentionally:

sm
md
lg
xl
2xl

Avoid unnecessary breakpoint overrides.

---

# Design Consistency

Prefer predefined spacing scale.

Good:

p-4
gap-6

Avoid:

p-[17px]
gap-[23px]

unless strictly necessary.

---

# Colors

Prefer semantic color usage.

Examples:

text-primary
bg-background
border-muted

Avoid arbitrary color values throughout the application.

Centralize colors in the design system.

---

# Typography

Use a consistent type scale.

Preferred hierarchy:

text-xs
text-sm
text-base
text-lg
text-xl
text-2xl
text-3xl

Avoid random sizing decisions.

---

# Layout

Prefer:

Flexbox for simple layouts.

Grid for complex layouts.

Avoid deeply nested containers.

---

# Components

When class combinations repeat:

Extract reusable components.

Examples:

Button
Card
Input
Modal
Badge

Do not duplicate large utility groups.

---

# Dark Mode

Support dark mode when required.

Use theme-based patterns.

Avoid hardcoded color assumptions.

---

# Accessibility

Verify:

- Contrast ratios
- Focus states
- Hover states
- Disabled states

Every interactive element must have a visible focus state.

---

# Performance

Avoid:

- Excessive conditional classes
- Overly complex utility chains

Keep components readable.

---

# Production Standards

Before merging:

- Remove unused classes
- Remove duplicated utilities
- Verify responsive behavior
- Verify accessibility
- Verify consistency with design system