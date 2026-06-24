# Frontend Claude System

Reusable Claude Code foundation for building modern frontend projects.

This repository provides agents, skills, rules, standards, and templates for creating production-ready web applications with Next.js, React, TypeScript, Tailwind CSS, SEO, accessibility, and performance best practices.

---

## Structure

```txt
.
├── README.md
├── CLAUDE.md
├── .gitignore
└── .claude/
    ├── PROJECT_START_PROMPT.md
    ├── settings.json
    ├── agents/
    ├── skills/
    ├── rules/
    ├── standards/
    └── templates/
```

---

## What this system includes

### CLAUDE.md

Main operating instructions for Claude Code.

Defines:

- Workflow
- Architecture standards
- Accessibility requirements
- SEO requirements
- Performance requirements
- Definition of Done

### Agents

Specialized reviewers and architects.

Examples:

- frontend-architect
- seo-specialist
- ui-reviewer
- accessibility-specialist
- performance-engineer
- conversion-specialist

### Skills

Reusable workflows.

Examples:

- create-landing-page
- generate-component
- seo-audit
- accessibility-audit
- performance-audit
- deployment-checklist

### Rules

Technology-specific coding standards.

Examples:

- React
- Next.js
- Tailwind CSS

### Standards

Quality standards.

Examples:

- Accessibility
- SEO
- UX
- Performance
- Code Review

### Templates

Project blueprints.

Examples:

- SaaS App
- Dashboard App
- Ecommerce Store
- Landing Page
- Marketing Site

---

# Quick Start

## 1. Create a new project

```bash
npx create-next-app@latest my-project
cd my-project
```

Recommended options:

- TypeScript
- ESLint
- Tailwind CSS
- App Router
- src directory

---

## 2. Copy the Claude System

Copy into the new repository:

```txt
CLAUDE.md
.claude/
.gitignore
```

---

## 3. Launch Claude Code

```bash
claude
```

---

## 4. Initialize the Project

Use:

```txt
Read CLAUDE.md and .claude/PROJECT_START_PROMPT.md.

Analyze this repository.

Do not write code yet.

Tell me:

1. What type of project this is
2. Which template applies
3. Which standards are relevant
4. Which agents should be used
5. What architecture you recommend
6. What implementation plan you propose
```

---

## 5. Provide Business Context

Example:

```txt
We are building a landing page for a web design agency.

Goal:
Generate leads.

Audience:
Small businesses.

Pages:
Home
Services
Portfolio
Contact

Primary CTA:
Book a consultation.
```

---

## 6. Plan Before Coding

Always start with planning.

Example:

```txt
Do not write code yet.

Use the relevant template, rules, standards and skills.

Create a complete implementation plan.
```

---

## 7. Implement

After approval:

```txt
Implement the approved plan.

Follow CLAUDE.md and all relevant standards.

Verify quality continuously.
```

---

## 8. Run Reviews

Accessibility:

```txt
Run the accessibility-audit skill.
```

SEO:

```txt
Run the seo-audit skill.
```

Performance:

```txt
Run the performance-audit skill.
```

Deployment:

```txt
Run the deployment-checklist skill.
```

---

## 9. Validate Against Definition of Done

```txt
Review the entire project against the Definition of Done in CLAUDE.md.

Tell me:

- What passes
- What fails
- What should be improved
```

---

# Recommended Workflow

```txt
Explore → Plan → Code → Review → Fix → Deploy
```

Never start large tasks by coding immediately.

For new sessions:

```txt
Read CLAUDE.md.

Summarize the current project.

Do not write code yet.
```

For unrelated work:

```txt
/clear
```

---

# Template Selection

| Project Type | Template |
|-------------|----------|
| SaaS | saas-app |
| Dashboard | dashboard-app |
| Ecommerce | ecommerce-store |
| Landing Page | landing-page |
| Marketing Website | marketing-site |

---

# Recommended First Prompt

```txt
Read CLAUDE.md and .claude/PROJECT_START_PROMPT.md.

We are starting a new project.

Project Type:
[saas / dashboard / ecommerce / landing page / marketing site]

Business Goal:
[describe]

Target Audience:
[describe]

Pages:
[list]

Visual Style:
[describe]

Do not write code yet.

Analyze the project and propose:

- Architecture
- Folder structure
- Components
- Risks
- Implementation plan
```

---

# Best Practices

- Plan before coding.
- Use templates whenever possible.
- Run audits before deployment.
- Keep CLAUDE.md generic.
- Keep business requirements in a separate PROJECT_BRIEF.md.
- Add new skills only when a workflow becomes repetitive.
- Prefer a few strong instructions over many weak ones.

---

# License

Use freely and adapt to your workflow.
