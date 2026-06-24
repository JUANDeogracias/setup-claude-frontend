# React Development Standards

## Philosophy

Build maintainable, reusable, and predictable React applications.

Prioritize:

1. Simplicity
2. Readability
3. Reusability
4. Performance

Avoid unnecessary abstractions.

---

# Component Design

## Single Responsibility

Each component should have one clear purpose.

Avoid components that:

* Fetch data
* Manage complex state
* Render multiple unrelated concerns

simultaneously.

---

## Component Size

Preferred:

* Under 200 lines

Review required:

* Above 300 lines

Refactor required:

* Above 500 lines

---

## Composition Over Inheritance

Prefer:

* Composition
* Children patterns
* Reusable wrappers

Avoid inheritance-based patterns.

---

# State Management

Priority Order

1. Local State
2. Context API
3. React Query
4. Global State Libraries

Do not introduce global state without justification.

---

## useState

Use for:

* Local UI state
* Toggle states
* Form interactions

Avoid storing derived state.

---

## useMemo

Only use when:

* Performance issue exists
* Expensive computation exists

Do not prematurely optimize.

---

## useEffect

Use only for:

* Side effects
* Subscriptions
* API integrations

Avoid:

* Derived state
* Data transformations

inside useEffect.

---

# Custom Hooks

Extract reusable logic when:

* Logic is duplicated
* State patterns repeat
* API interactions repeat

Naming:

useFeatureName

Examples:

useAuth

useProducts

useTheme

---

# Props

Always:

* Type props
* Use descriptive names

Avoid:

* Boolean explosions
* Ambiguous prop names

Bad:

isBig

Good:

size="large"

---

# Data Fetching

Prefer:

* Server Components when possible
* React Query for client-side data

Avoid manual fetch logic duplication.

---

# Forms

Preferred Stack:

* React Hook Form
* Zod

Requirements:

* Validation
* Error states
* Loading states

---

# Accessibility

All components must support:

* Keyboard navigation
* Focus management
* Semantic HTML

---

# Testing

Critical business logic should be testable.

Prefer:

* Unit tests
* Integration tests

Avoid testing implementation details.

---

# Code Quality

Never use:

any

unless absolutely necessary.

Prefer:

strict TypeScript.

No dead code.

No unused imports.

No console.log in production code.
