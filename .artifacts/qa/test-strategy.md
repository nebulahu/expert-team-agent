# Test Strategy

## Car News Vertical Website (汽车新闻垂类网站)

**Revision**: 2 (Re-validation)
**Date**: 2026-06-20

---

## Test Approach

### Test Levels and Rationale

| Level | Scope | Tools | Why |
|-------|-------|-------|-----|
| **Unit Tests** | Utility functions, service layer, hooks, contexts, config, sanitize/escape utilities | Vitest + Testing Library (frontend), Node built-in test runner (backend) | Fast feedback on isolated logic; validate string formatting, validation rules, API error handling, token management, HTML sanitization |
| **Component Tests** | Shared UI components (Breadcrumb, Pagination, ArticleCard, ErrorBanner, EmptyState, DeleteConfirmDialog) | Vitest + Testing Library + jsdom | Verify render output, user interactions, accessibility attributes, and state transitions without full page setup |
| **Integration Tests** | API endpoints, database operations, auth flow | Manual API testing (curl or Postman), backend server running with SQLite | Verify end-to-end request flow: route -> middleware -> controller -> model -> database; validate auth, error responses, pagination, data integrity |
| **E2E / Visual** | Full page rendering, responsive behavior, admin workflows | Manual browser testing at multiple viewports | Validate all 5 UI states per page, responsive breakpoints, touch targets, keyboard navigation, screen reader support |

### Backend Test Coverage (Added in Revision 2)

The backend now includes 21 automated tests across 2 test suites:

| Test Suite | Tests | Coverage |
|-----------|-------|----------|
| config.test.js | 11 | JWT secret generation, bcrypt password hashing, CORS origin default, env var overrides, config shape validation |
| sanitize.test.js | 10 | HTML sanitization (whitelist tags, strip scripts, enforce link/image attributes), stripHtml, escapeRegex |

These tests execute via `node --test tests/*.test.js` and all 21 pass successfully.

---

## Scope

### What Is Tested

- **Must Have Features** (AC-1 through AC-5):
  - Browse articles by category
  - Read full article detail
  - Admin create and publish article
  - Search articles by keyword
  - Responsive browsing on mobile

- **Should Have Features** (AC-6 through AC-8):
  - Filter articles by category and date
  - Admin edit existing article
  - Paginate through article lists

- **Could Have Features** (AC-9 through AC-11):
  - Admin delete article
  - View related articles on detail page
  - Admin view all articles with status indicators

- **Cross-Cutting Concerns**:
  - Authentication and authorization (bcrypt-hashed passwords, JWT with random-generated secret fallback)
  - XSS prevention (server-side sanitize-html, parameterized SQL queries)
  - API error handling
  - Form validation (client and server -- PUT route now has validation middleware)
  - Accessibility (WCAG 2.1 AA)
  - Responsive design at all 5 breakpoints

### What Is NOT Tested

- **Won't Have Features** (AC-12, AC-13, AC-14): Reader registration, commenting, social sharing -- not implemented
- Production deployment infrastructure
- Load/stress testing beyond rate limiter verification
- Database migration rollback
- Cross-browser testing beyond Chromium-based dev tools
- Real device testing on physical iOS/Android devices

---

## Risk Areas (Requiring Extra Coverage)

**Status Update**: All 7 defects from the previous QA round are now FIXED. All 3 Critical and 4 High review findings are resolved. The risk profile has significantly improved.

| Risk | Severity | Status | Notes |
|------|----------|--------|-------|
| XSS via article body | Critical | MITIGATED | Server-side sanitize-html with strict tag whitelist; client-side rendering via dangerouslySetInnerHTML on server-sanitized content |
| Unauthenticated admin access | Critical | MITIGATED | All admin routes behind authenticate middleware; rate limiting on login; bcrypt password comparison |
| Hardcoded JWT secret | Critical | FIXED | Random crypto fallback generates 64-byte hex secret if JWT_SECRET not set |
| Plain-text admin credentials | Critical | FIXED | bcrypt hashing at startup; plain text never stored in config |
| Search keyword highlighting | High | FIXED | ArticleCard now calls highlightText() on title and excerpt when searchKeyword prop is provided |
| Cover image missing placeholder | High | FIXED | ArticleDetail now renders coverPlaceholder div with "暂无封面图" and SVG icon |
| Empty search query behavior | High | FIXED | SearchResults omits `q` parameter when query is empty, fetching all articles |
| Missing PUT validation middleware | High | FIXED | PUT route now uses validate(createArticleValidations) middleware |
| Token in localStorage (XSS risk) | Medium | ACCEPTED | Documented tradeoff for MVP; recommendation for httpOnly cookies in production |

---

## Environment Requirements

| Component | Requirement |
|-----------|------------|
| Node.js | 20.x or later |
| Backend Dependencies | Installed via `npm install` in `src/backend/` |
| Frontend Dependencies | Installed via `npm install` in `src/frontend/` |
| Database | SQLite (auto-created at `src/backend/data/car-news.db`) |
| Backend Server | `npm run setup && npm start` in `src/backend/` -- runs on port 3000 |
| Frontend Dev Server | `npm run dev` in `src/frontend/` -- runs on port 5173 |
| Browser | Chromium-based (Chrome/Edge) 120+ with DevTools for viewport simulation |

### Setup Commands

```bash
# Backend
cd src/backend
npm install
npm run setup
npm start

# Frontend (separate terminal)
cd src/frontend
npm install
npm run dev
```

Admin credentials: Username defaults to `admin`. Password must be set via `ADMIN_PASSWORD` environment variable or a random one is generated and displayed at startup.

---

## Entry/Exit Criteria

### Entry Criteria

- All implementation code committed to `src/`
- Backend server starts without errors
- Frontend dev server starts without errors
- Database migrated and seeded (17 articles: 15 published, 2 drafts)
- All 70 frontend unit/component tests pass
- All 21 backend unit tests pass

### Exit Criteria

- All Must Have acceptance criteria have at least one test case with PASS status
- All Should Have and Could Have acceptance criteria have at least one test case
- No Critical or High severity defects remain open
- Edge cases documented and verified
- Test summary report completed with automated test pass rate of 100%
- Defect report filed with reproduction steps for all findings
- All 7 previous defects verified as FIXED
- All 3 Critical and 4 High review findings verified as resolved
