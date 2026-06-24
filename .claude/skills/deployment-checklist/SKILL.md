# Deployment Checklist Skill

## Purpose

Verify that a web application is production-ready before deployment.

---

## Build Verification

Confirm:

* Build completes successfully
* No TypeScript errors
* No lint errors
* No failing tests

---

## Environment Variables

Verify:

* Required variables exist
* Sensitive values are not exposed
* Public variables use proper prefixes

For Next.js:

* NEXT_PUBLIC_* only when necessary

---

## Security Review

Verify:

* No secrets committed
* No API keys exposed
* No debug endpoints active

Review:

* Headers
* Authentication
* Authorization

---

## SEO Verification

Verify:

* Metadata present
* Canonicals present
* Sitemap available
* Robots configuration correct

---

## Accessibility Verification

Verify:

* Keyboard navigation
* Contrast compliance
* Form accessibility

---

## Performance Verification

Verify:

* Images optimized
* Bundle size reasonable
* Lazy loading implemented

Review:

* Core Web Vitals risks

---

## Analytics Verification

Verify:

* Analytics configured
* Conversion events configured
* Error monitoring configured

Examples:

* GA4
* Plausible
* PostHog
* Sentry

---

## Production Readiness Score

Rate:

* Security
* Performance
* Accessibility
* SEO
* Stability

---

## Deliverables

### Deployment Score

### Critical Blockers

### Recommended Improvements

### Go / No-Go Recommendation
