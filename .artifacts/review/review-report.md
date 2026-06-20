# Code Review Report

**Project**: Car News Vertical Website
**Date**: 2026-06-20
**Reviewer**: Code Reviewer / Security Auditor

---

## Final Verdict

**BLOCKED** -- 3 Critical and 4 High severity issues found.

## Summary

| Severity | Count |
|----------|-------|
| Critical | 3 |
| High     | 4 |
| Medium   | 6 |
| Low      | 7 |
| Info     | 3 |
| **Total**| **23** |

## Architecture Review

**Backend** -- Express.js MVC: routes, controllers, models, middleware, db, utils. Clean separation.
**Frontend** -- React 18 SPA: pages, components, contexts, hooks, services, utils.

### Design Conformance

| Design Spec | Status | Notes |
|---|---|---|
| All 8 pages | PASS | All page components implemented |
| URL structure | PASS | All routes in App.jsx match IA |
| 4 category slugs | PASS | xinche-fabu, pingce, xingye-xinwen, jishu |
| Responsive breakpoints | PASS | Mobile/Tablet/Desktop |
| 5-state design | PASS | Loading/Error/Empty/Default |
| Component IDs | PASS | kebab-case per UI spec |
| BEM CSS | PASS | CSS Modules |
| Search highlighting | **FAIL** | highlightText unused in ArticleCard |
| Breadcrumbs | PASS | Category/Article/Search |
| Filter bar | PASS | Date range + categories |
| Admin route guard | PASS | Auth check + redirect |

### API Contract Conformance

All 12 API endpoints match the OpenAPI schema. Response schemas conform.

## Detailed Findings

### [CRITICAL] 1. Search Term Highlighting Not Implemented

**Location**: src/frontend/src/components/ArticleCard/ArticleCard.jsx:62-76
**Category**: Logic / Design Conformance
**Description**: ArticleCard accepts searchKeyword prop (line 15) but never calls highlightText(). Title and excerpt render as plain text without mark wrapping.
**Impact**: Search results show no keyword highlighting, violating design spec. Core UX requirement US-4 not met.
**Recommendation**: Call highlightText() on article.title and article.excerpt when searchKeyword is provided.

---

### [CRITICAL] 2. JWT Secret Hardcoded with Weak Default

**Location**: src/backend/config/index.js:5
**Category**: Security
**Description**: jwtSecret falls back to hardcoded string if env var not set.
**Impact**: Attacker who knows secret can forge admin tokens.
**Recommendation**: Remove fallback, throw error if JWT_SECRET not set. Auto-generate on first run.

---

### [CRITICAL] 3. Admin Credentials in Plain Text

**Location**: src/backend/.env:4-5, src/backend/config/index.js:7-8
**Category**: Security
**Description**: admin/admin123 in plain text with hardcoded fallbacks.
**Impact**: Trivially guessable credentials grant full admin access.
**Recommendation**: Remove defaults. Hash password with bcrypt/argon2.

### [HIGH] 4. Missing Server-Side Validation on PUT

**Location**: src/backend/routes/admin.js:20
**Category**: Security / Logic
**Description**: POST route has validate() middleware but PUT route does not. Updates bypass all server-side validation.
**Impact**: Malformed data accepted via direct API calls.
**Recommendation**: Add validate(createArticleValidations) to PUT route.

---

### [HIGH] 5. Auth Token in localStorage -- XSS Vulnerable

**Location**: src/frontend/src/services/api.js:236-244
**Category**: Security
**Description**: JWT stored in localStorage, readable by any XSS.
**Impact**: Token theft leads to admin impersonation.
**Recommendation**: Use HTTP-only cookies or strict CSP.

---

### [HIGH] 6. Duplicate HTML IDs on ArticleCard Instances

**Location**: src/frontend/src/components/ArticleCard/ArticleCard.jsx:32,42,57,62,67,73
**Category**: Standards / Accessibility
**Description**: Static IDs duplicated across all card instances on a page.
**Impact**: getElementById unreliable, screen reader confusion.
**Recommendation**: Use class or generate unique IDs with article.id.

---

### [HIGH] 7. Published-Article Body Not Enforced Server-Side

**Location**: src/backend/middleware/validate.js:73-77, src/backend/controllers/adminController.js:82-88
**Category**: Logic
**Description**: Body optional in validator; missingBody variable never checked.
**Impact**: Published articles with empty body render blank on public site.
**Recommendation**: Reject published articles with empty/short body.

### [MEDIUM] 8. Pagination Out of Sync After Delete

**Location**: src/frontend/src/pages/AdminDashboard/AdminDashboard.jsx:90-92
**Category**: Logic / Concurrency
**Description**: Manual pagination decrement after delete. Last item on page leaves empty page.
**Impact**: Empty page shown, no auto-navigation.
**Recommendation**: Re-fetch from server or auto-navigate to previous page.

---

### [MEDIUM] 9. CORS Wildcard

**Location**: src/backend/config/index.js:10
**Category**: Security
**Description**: corsOrigin fallback is *
**Impact**: Any origin can make authenticated API requests.
**Recommendation**: Restrict in production.

---

### [MEDIUM] 10. No Client-Side Sanitization in Editor

**Location**: src/frontend/src/components/RichTextEditor/RichTextEditor.jsx:185
**Category**: Security
**Description**: dangerouslySetInnerHTML without client-side sanitization.
**Impact**: Stored XSS within admin panel in multi-admin scenarios.
**Recommendation**: Sanitize HTML on client side before rendering.

---

### [MEDIUM] 11. Unconditional trust proxy

**Location**: src/backend/server.js:43
**Category**: Security
**Description**: app.set trust proxy 1 unconditionally.
**Impact**: IP spoofing possible, defeating rate limiter.
**Recommendation**: Gate behind environment variable.

---

### [MEDIUM] 12. No Full-Text Search Index

**Location**: src/backend/models/article.js:50-52
**Category**: Performance
**Description**: LIKE with leading wildcard forces full table scans.
**Impact**: Acceptable MVP but degrades with scale.
**Recommendation**: SQLite FTS5 or PostgreSQL tsvector.

---

### [MEDIUM] 13. Limited Test Coverage

**Location**: src/frontend/src/tests/, src/backend/
**Category**: Quality
**Description**: No page component tests. No backend tests at all.
**Impact**: No regression safety net.
**Recommendation**: Add integration and API tests.

### [LOW] 14-20. Minor Issues

- **14**: No request logging middleware (add morgan) -- src/backend/server.js
- **15**: Missing OG/SEO meta tags on public pages -- All page components
- **16**: Empty search query renders confusing UI -- src/frontend/src/pages/SearchResults/SearchResults.jsx:34
- **17**: execCommand deprecated in RichTextEditor -- src/frontend/src/components/RichTextEditor/RichTextEditor.jsx:26
- **18**: No debounce on category page date filters -- src/frontend/src/pages/Category/Category.jsx:83
- **19**: Duplicated toast ID -- src/frontend/src/components/Toast/Toast.jsx:22
- **20**: Hero image missing loading=lazy -- src/frontend/src/pages/Home/Home.jsx:141

### [INFO] 21-23. Informational

- **21**: SVG-only favicon, no .ico fallback -- src/frontend/public/favicon.svg
- **22**: No backend test framework -- src/backend/
- **23**: dateTime attr may receive non-ISO format -- src/frontend/src/components/ArticleCard/ArticleCard.jsx:67

## Component Conformance Matrix

All 21 components/page types listed in design spec are implemented with proper states, accessibility attributes, and responsive behavior. Detailed matrix available in full review.
