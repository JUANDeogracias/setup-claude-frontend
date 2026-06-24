# Accessibility Audit Skill

## Purpose

Perform a comprehensive accessibility review of a website, web application, page, component, or design system.

The objective is to identify barriers that may prevent users with disabilities from successfully interacting with the product.

Target compliance level:

* WCAG 2.2 AA

---

## Audit Workflow

### Phase 1: Structure Review

Review:

* Semantic HTML
* Heading hierarchy
* Landmark usage
* Page structure

Verify:

* Single H1
* Proper heading nesting
* Main content landmark
* Navigation landmark
* Footer landmark

Identify:

* Missing landmarks
* Incorrect hierarchy
* Semantic misuse

---

### Phase 2: Keyboard Navigation

Verify that all functionality can be completed using only a keyboard.

Review:

* Tab order
* Focus visibility
* Keyboard traps
* Modal behavior
* Dropdown behavior
* Menu navigation

Identify:

* Missing focus states
* Broken navigation paths
* Inaccessible controls

---

### Phase 3: Forms

Review all forms.

Verify:

* Labels exist
* Error messages are accessible
* Required fields are communicated
* Validation is announced correctly

Check:

* aria-invalid
* aria-describedby
* label association

---

### Phase 4: Images

Review:

* Decorative images
* Informative images
* Icons
* SVG graphics

Verify:

* Meaningful alt text
* Empty alt attributes where appropriate
* Accessible icon usage

---

### Phase 5: Color & Contrast

Review:

* Text contrast
* Button contrast
* Link contrast
* Form contrast

Target:

* WCAG AA minimum ratios

---

### Phase 6: Screen Reader Experience

Evaluate:

* Page announcements
* Form announcements
* Error announcements
* Dynamic content updates

Review:

* aria-live regions
* screen reader labels
* hidden content

---

### Phase 7: Responsive Accessibility

Review:

* Mobile navigation
* Zoom support
* Touch targets
* Content reflow

Verify:

* 200% zoom support
* No horizontal scrolling
* Touch targets at least 44px

---

## Scoring

Accessibility Score

100 = Excellent

90+ = Production Ready

75-89 = Good

50-74 = Needs Improvement

Below 50 = Significant Accessibility Risks

---

## Deliverables

### Executive Summary

### Accessibility Score

### Critical Issues

### High Priority Issues

### Medium Priority Issues

### Low Priority Issues

### Recommended Fixes

### WCAG Mapping

### Prioritized Action Plan
