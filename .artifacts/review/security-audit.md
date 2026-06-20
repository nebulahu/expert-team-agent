# Security Audit Report

**Project**: Car News Vertical Website
**Date**: 2026-06-20
**Auditor**: Code Reviewer / Security Auditor

---

## OWASP Top 10 Assessment

### 1. Injection (SQL, NoSQL, Command)

**Verdict**: PASS

SQL Injection: Parameterized queries via better-sqlite3 prepared statements with named parameters (@param). No string concatenation in SQL. Column names validated against whitelist before interpolation.

NoSQL Injection: N/A (SQLite only).

Command Injection: No shell commands executed. File system operations limited to db path creation.

HTML Injection: sanitize-html library strips all non-whitelisted tags. Only h1-h3, p, ul, ol, li, img, strong, em, a, blockquote allowed. Links forced to noopener/noreferrer with target=_blank. Images get lazy loading and required alt attributes.

### 2. Broken Authentication

**Verdict**: FAIL

Issues found:
- JWT secret has hardcoded fallback (src/backend/config/index.js:5)
- Admin credentials are weak defaults (admin/admin123) stored in plain text
- No password hashing (bcrypt/argon2)
- No account lockout beyond rate limiting
- No password complexity requirements

Positive aspects:
- JWT with configurable expiration (24h default)
- Token expiry handled with distinct TOKEN_EXPIRED error
- Rate limiting on login: 5 attempts/minute/IP
- Bearer token format validated

### 3. Sensitive Data Exposure

**Verdict**: FAIL

Issues:
- JWT token stored in localStorage (accessible to any JS)
- Admin password in plain text in .env file
- JWT secret in plain text in .env file
- No encryption at rest for database
- Server startup logs admin credentials to console (server.js:76)

Positive:
- Helmet security headers enabled
- HTTPS enforcement left to reverse proxy (acceptable)

### 4. XML External Entities (XXE)

**Verdict**: NA

No XML parsing in the application. JSON-only API. No file upload functionality.

### 5. Broken Access Control

**Verdict**: PASS (with notes)

Positives:
- All admin routes protected by authenticate middleware (routes/admin.js:8)
- Public article endpoint filters by status=published (articleController.js:27)
- Admin article endpoint returns all statuses (adminController.js:14)
- Article detail enforces published-only for public access (articleController.js:62)
- Frontend AdminLayout checks auth and redirects with return URL
- JWT payload includes role field (currently editor only)

Notes:
- Single role (editor) -- no RBAC granularity needed for MVP
- No resource ownership concept (all editors have equal access)
- CORS wildcard (*) weakens access control boundaries

### 6. Security Misconfiguration

**Verdict**: FAIL

Issues:
- JWT secret has hardcoded default (config/index.js:5)
- Admin credentials have hardcoded defaults (config/index.js:7-8)
- CORS origin defaults to wildcard * (config/index.js:10)
- Unconditional trust proxy (server.js:43)
- Admin credentials logged to console on startup (server.js:76)
- No CSP header configured
- .env file present in source tree (though .gitignored)

Positives:
- Helmet adds several security headers
- express.json body size limited to 1mb
- URL-encoded body parsing disabled (extended: false)

### 7. Cross-Site Scripting (XSS)

**Verdict**: PASS (with notes)

Stored XSS via article body:
- Server-side: sanitize-html strips all non-whitelisted tags and attributes before DB insert (adminController.js:79,138)
- Allowed tags limited to: h1-h3, p, ul, ol, li, img, strong, em, a, blockquote
- Links forced to rel=noopener noreferrer target=_blank
- Images get forced alt and loading=lazy attributes
- Allowed URL schemes restricted to http, https, mailto

Reflected XSS:
- No user input reflected directly in HTML without sanitization
- Search queries URL-encoded via encodeURIComponent
- API responses are JSON only, not rendered as HTML directly

Client-side concerns:
- RichTextEditor uses dangerouslySetInnerHTML without client-side sanitization (Medium risk, admin-only)
- ArticleDetail renders body via dangerouslySetInnerHTML from server-sanitized content (acceptable)
- No CSP header to provide defense-in-depth against XSS

### 8. Insecure Deserialization

**Verdict**: PASS

- express.json() is the only deserializer (standard, safe)
- No custom deserialization logic
- No eval(), new Function(), or similar
- JWT verification uses standard jsonwebtoken library
- No serialized objects stored in cookies or localStorage beyond simple strings

### 9. Using Components with Known Vulnerabilities

**Verdict**: PASS (with notes)

Backend (npm audit): 0 vulnerabilities across 143 dependencies.
Frontend (npm audit): 1 moderate (esbuild <=0.24.2) and 1 high (vite 5.3.1 with path traversal bypass on Windows).

The esbuild vulnerability (GHSA-67mh-4wv8-2f99) affects dev server only -- not production builds.
The vite vulnerability (GHSA-fx2h-pf6j-xcff) is a Windows-specific fs.deny bypass -- affects dev server only.

Both are dev-dependency-only issues. Production builds use static files served by Express or a reverse proxy (nginx), not the Vite dev server.

Recommendation: Update vite to latest version when available. The fix requires a major version bump to vite 6+.

### 10. Insufficient Logging & Monitoring

**Verdict**: FAIL

Issues:
- No request logging middleware (no morgan, no winston, no pino)
- Error handler logs to console.error only (not persisted)
- No audit log for admin actions (create/edit/delete not logged)
- No log levels or structured logging
- No monitoring or health check alerting

Positive:
- Health check endpoint exists at GET /api/health
- Consistent error response format includes machine-readable codes

---

## Auth Review

### Token Handling

| Aspect | Implementation | Assessment |
|---|---|---|
| Token type | JWT (HS256) | Standard |
| Secret strength | Hardcoded default (weak) | **FAIL** |
| Token storage | localStorage | **FAIL** (XSS-vulnerable) |
| Token expiry | 24h (configurable) | Acceptable |
| Token refresh | Not implemented | Acceptable for MVP |
| Token validation | jsonwebtoken.verify | Standard |
| Expired token handling | Returns TOKEN_EXPIRED code | Good |
| Token on logout | Cleared from localStorage | Acceptable |

### Session Management

- Stateless JWT -- no server-side sessions. Acceptable for API.
- No session fixation risk (stateless).
- No concurrent session limits (not needed for single-admin MVP).

### Role-Based Access Control

- Single role: editor. All authenticated users have equal access.
- JWT payload includes role field for future RBAC.
- No granular permissions (acceptable for MVP).

### CORS Configuration

- Origin: wildcard * by default -- **FAIL**
- Methods: GET, POST, PUT, DELETE, OPTIONS -- appropriate
- Allowed headers: Content-Type, Authorization -- appropriate
- Max age: 86400 (24h preflight cache) -- good
- Credentials: not enabled (appropriate for Bearer token auth)

---

## Input Validation & Sanitization Review

### Server-Side Validation (express-validator)

| Endpoint | Validation | Status |
|---|---|---|
| POST /api/auth/login | username required, password required | PASS |
| POST /api/admin/articles | title, category, body, coverImageUrl, excerpt, author, status, publishDate | PASS |
| PUT /api/admin/articles/:id | **NO VALIDATION** | **FAIL** |
| GET /api/articles | category, q, dateFrom, dateTo, page, pageSize | PASS |

### HTML Sanitization

- Library: sanitize-html v2.13.0
- Allowed tags: h1, h2, h3, p, ul, ol, li, img, strong, em, a, blockquote
- Allowed URL schemes: http, https, mailto
- Links: rel=noopener noreferrer, target=_blank enforced
- Images: alt and loading=lazy enforced
- Applied: server-side before DB insert/update (controllers/adminController.js:79,138)
- NOT applied: client-side in RichTextEditor (gap identified)

### Additional Protections

- express.json body size limit: 1mb (server.js:39)
- URL-encoded body parsing with extended: false (prevents nested objects)
- express-validator chains with .trim(), .isLength(), .matches()
- Search keywords escaped for regex in highlightText utility

---

## CSRF Assessment

- API uses Bearer token authentication (Authorization header), not cookies.
- CSRF attacks require cookie-based auth to be viable.
- No state-changing GET endpoints (all mutations use POST/PUT/DELETE).
- CORS configured but wildcard origin reduces protection.
**Verdict**: PASS (token-based auth inherently CSRF-safe).

Note: If migrating to cookie-based auth, CSRF tokens or SameSite cookies would be required.

---

## Dependency Vulnerability Scan

### Backend (npm audit)
- **0 vulnerabilities** across 143 dependencies.
- Key packages: express 4.21.0, better-sqlite3 11.0.0, jsonwebtoken 9.0.2, sanitize-html 2.13.0, helmet 7.1.0, cors 2.8.5, express-rate-limit 7.4.0, express-validator 7.2.0

### Frontend (npm audit)
- **2 vulnerabilities** (both dev-dependency only):
  - esbuild <=0.24.2: Moderate -- dev server request leakage (GHSA-67mh-4wv8-2f99)
  - vite 5.3.1: High -- Windows fs.deny bypass (GHSA-fx2h-pf6j-xcff)
- Both affect dev server only, not production builds.
- Fix requires major version update (vite 6+).
- Key packages: react 18.3.1, react-router-dom 6.23.1, vite 5.3.1

---

## Data Exposure Risks

| Risk | Status |
|---|---|
| Draft articles visible to public | Protected -- public endpoints filter status=published |
| Admin credentials in logs | **FAIL** -- server.js:76 logs credentials on startup |
| JWT secret in source | **FAIL** -- hardcoded fallback in config/index.js:5 |
| Database file accessible | SQLite file in data/ directory, not served by Express |
| Error stack traces leaked | Protected -- global error handler returns generic message |
| Sensitive headers | Helmet removes X-Powered-By |
| .env file | .gitignored but present in source tree |

---

## OWASP Summary

| # | Category | Verdict |
|---|----------|--------|
| 1 | Injection | PASS |
| 2 | Broken Authentication | FAIL |
| 3 | Sensitive Data Exposure | FAIL |
| 4 | XML External Entities (XXE) | NA |
| 5 | Broken Access Control | PASS |
| 6 | Security Misconfiguration | FAIL |
| 7 | Cross-Site Scripting (XSS) | PASS |
| 8 | Insecure Deserialization | PASS |
| 9 | Components with Known Vulns | PASS |
| 10 | Insufficient Logging & Monitoring | FAIL |

**Pass**: 5 | **Fail**: 4 | **NA**: 1

---

## Final Verdict

**BLOCKED**

Four OWASP categories fail, and 3 Critical + 4 High severity issues are identified that must be addressed:

1. **[CRITICAL]** Remove hardcoded JWT secret. Make it required at startup.
2. **[CRITICAL]** Hash admin password with bcrypt/argon2. Remove plain-text defaults.
3. **[CRITICAL]** Fix search term highlighting (design requirement).
4. **[HIGH]** Add server-side validation to PUT /api/admin/articles/:id.
5. **[HIGH]** Migrate token storage from localStorage to HTTP-only cookies.
6. **[HIGH]** Fix duplicate HTML IDs in ArticleCard component.
7. **[HIGH]** Enforce body requirement for published articles server-side.
8. **[MEDIUM]** Restrict CORS origin in production.
9. **[MEDIUM]** Add client-side sanitization to RichTextEditor.
10. **[MEDIUM]** Add audit logging for admin actions.
11. **[MEDIUM]** Add request logging.
12. **[MEDIUM]** Remove admin credentials from startup console log.

Once these items are addressed, the application will meet security and design requirements for production deployment.
