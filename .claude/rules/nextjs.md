# Next.js Development Standards

## Framework Version

Target:

Latest stable Next.js App Router architecture.

Avoid Pages Router unless explicitly required.

---

# Routing

Use:

app/

structure.

Organize routes by feature.

Example:

app/
├── dashboard/
├── pricing/
├── blog/
└── contact/

---

# Server Components

Default:

Server Components.

Client Components only when necessary.

---

## Client Components

Use "use client" only when:

* State exists
* Effects exist
* Browser APIs are required
* Event handlers are required

Minimize client-side JavaScript.

---

# Data Fetching

Priority Order

1. Server Components
2. Server Actions
3. Route Handlers
4. React Query

Avoid unnecessary client-side fetching.

---

# Server Actions

Prefer Server Actions for:

* Form submissions
* Mutations
* CRUD operations

Keep actions close to the feature.

---

# Metadata

Every page must provide:

* Title
* Description
* OpenGraph
* Twitter Metadata

Example:

export const metadata

should exist whenever possible.

---

# SEO

Requirements:

* Canonical URLs
* Sitemap
* Robots.txt
* Structured Data

Implement:

* FAQ Schema
* Product Schema
* Organization Schema

when applicable.

---

# Images

Always use:

next/image

Requirements:

* Width
* Height
* Alt text

Avoid raw img tags.

---

# Fonts

Use:

next/font

Avoid external font loading when possible.

---

# Performance

Target:

* LCP < 2.5s
* CLS < 0.1
* INP < 200ms

Prefer:

* Static rendering
* ISR
* Streaming

where appropriate.

---

# Error Handling

Implement:

* error.tsx
* loading.tsx
* not-found.tsx

for critical routes.

---

# Security

Never expose:

* API keys
* Secrets
* Sensitive business logic

Use environment variables correctly.

---

# Folder Structure

Preferred:

src/
├── app/
├── components/
├── features/
├── hooks/
├── lib/
├── services/
├── types/
└── utils/

Feature-based organization is preferred over file-type organization.

---

# Production Readiness Checklist

Before deployment verify:

* Build passes
* Lint passes
* Types pass
* Metadata exists
* Accessibility reviewed
* Performance reviewed
* SEO reviewed
