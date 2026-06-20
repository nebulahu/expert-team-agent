# Implementation Notes

## Car News Vertical Website (汽车新闻垂类网站)

---

## 1. Technology Stack

| Layer | Technology | Justification |
|---|---|---|
| Runtime | Node.js 20+ | JavaScript ecosystem, widely supported |
| Framework | Express 4.21 | Minimal, well-known, large middleware ecosystem |
| Database | SQLite via better-sqlite3 | Zero-configuration, file-based, synchronous API for reliability; suitable for MVP scale |
| Auth | JSON Web Token (jsonwebtoken), bcryptjs | Stateless token-based authentication; admin password bcrypt-hashed at rest |
| Validation | express-validator | Declarative validation chains, integration with Express middleware |
| Security | Helmet, CORS, sanitize-html | Helmet sets secure HTTP headers; sanitize-html prevents XSS in article body content |
| Rate Limiting | express-rate-limit | Login brute-force protection (5 attempts/minute per IP) |
| Dev Dependencies | None (pure runtime deps) | Minimal footprint for MVP |

---

## 2. Database Schema

### Table: `articles`

| Column | Type | Constraints | Description |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | Unique article identifier |
| title | TEXT | NOT NULL, CHECK(length >= 1 AND length <= 200) | Article title |
| category | TEXT | NOT NULL, CHECK IN ('xinche-fabu','pingce','xingye-xinwen','jishu') | Category slug |
| author | TEXT | NOT NULL DEFAULT '编辑团队' | Author name |
| body | TEXT | NOT NULL DEFAULT '' | Rich text HTML body content (sanitized) |
| cover_image_url | TEXT | NULLABLE | External image URL |
| excerpt | TEXT | NULLABLE | Custom excerpt or auto-generated |
| status | TEXT | NOT NULL DEFAULT 'draft', CHECK IN ('draft','published') | Publication status |
| publish_date | TEXT | NOT NULL | ISO 8601 date (YYYY-MM-DD) |
| created_at | TEXT | NOT NULL DEFAULT datetime('now') | Creation timestamp |
| updated_at | TEXT | NOT NULL DEFAULT datetime('now') | Last update timestamp |

### Indexes

- `idx_articles_category` on `(category)` — fast category filtering
- `idx_articles_status` on `(status)` — fast status filtering
- `idx_articles_publish_date` on `(publish_date)` — fast date sorting
- `idx_articles_category_status` on `(category, status)` — combined filter for category pages

---

## 3. Architecture

### Directory Structure

```
src/backend/
├── server.js              # Entry point: Express app setup, middleware, route mounting
├── package.json
├── .env                   # Environment configuration
├── config/
│   └── index.js           # Centralized config from env vars with defaults
├── db/
│   ├── index.js           # Database connection singleton (better-sqlite3)
│   ├── migrate.js         # Schema creation script
│   └── seed.js            # Sample data (17 articles: 15 published, 2 drafts)
├── middleware/
│   ├── auth.js            # JWT token verification middleware
│   ├── errorHandler.js    # Global error handler with structured error responses
│   ├── rateLimiter.js     # Login rate limiter + general API limiter
│   └── validate.js        # express-validator rules and Chinese error messages
├── routes/
│   ├── articles.js        # Public article endpoints
│   ├── auth.js            # Login + current user
│   ├── admin.js           # Admin CRUD (authenticated)
│   ├── categories.js      # Category listing
│   └── health.js          # Health check
├── controllers/
│   ├── articleController.js   # Public article list/detail/related
│   ├── adminController.js     # Admin CRUD operations
│   ├── authController.js      # Login and token generation
│   └── categoryController.js  # Category data
├── models/
│   └── article.js         # Data access layer (Repository pattern)
└── utils/
    └── sanitize.js        # HTML sanitization and regex escaping
```

### Design Patterns

- **Repository Pattern**: `models/article.js` encapsulates all database operations. Controllers never touch SQL directly.
- **Middleware Chain**: Express middleware handles auth, validation, rate limiting before controllers execute.
- **Centralized Error Handling**: All errors flow through `errorHandler.js` which formats consistent JSON error responses.
- **Contract-First**: API schema (`api-schema.yaml`) was written before any code, ensuring frontend team could start in parallel.

### Request Flow

```
HTTP Request
  → CORS (cors)
  → Security Headers (helmet)
  → Rate Limiter (express-rate-limit)
  → Body Parser (express.json)
  → Route Match (express Router)
  → Auth Middleware (JWT verify, admin routes only)
  → Validation Middleware (express-validator)
  → Controller (business logic)
  → Model (database query)
  → JSON Response
(Errors caught by errorHandler at any stage)
```

---

## 4. API Endpoints

### Public

| Method | Path | Description |
|---|---|---|
| GET | `/api/health` | Health check (no auth) |
| GET | `/api/categories` | List 4 article categories |
| GET | `/api/articles` | List published articles (paginated, filterable) |
| GET | `/api/articles/:id` | Get single published article |
| GET | `/api/articles/:id/related` | Get up to 5 related articles (same category) |

### Auth

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/login` | Admin login (rate-limited: 5/min) |
| GET | `/api/auth/me` | Current admin user info (authenticated) |

### Admin (authenticated)

| Method | Path | Description |
|---|---|---|
| GET | `/api/admin/articles` | List all articles including drafts |
| POST | `/api/admin/articles` | Create article |
| GET | `/api/admin/articles/:id` | Get article detail (includes drafts) |
| PUT | `/api/admin/articles/:id` | Update article |
| DELETE | `/api/admin/articles/:id` | Delete article permanently |

---

## 5. Security

### Authentication
- JWT tokens signed with HS256 using configurable secret (`JWT_SECRET` env var)
- If `JWT_SECRET` is not set, a cryptographically strong random secret (128 hex chars) is generated at startup with a clear console warning (tokens invalidated on restart)
- Tokens expire after configurable duration (default: 24 hours)
- All admin routes protected by `authenticate` middleware
- Invalid/expired tokens return 401 with Chinese error messages
- **Admin password is bcrypt-hashed**: plain text is never stored in memory or logs. Use `ADMIN_PASSWORD` env var (hashed at startup) or `ADMIN_PASSWORD_HASH` (pre-hashed bcrypt string).

### Input Validation
- **All admin write endpoints (POST + PUT)** validated with express-validator
- Published articles with empty/missing body are rejected server-side (400 error)
- Body content sanitized via sanitize-html (only h1-h3, p, ul, ol, li, img, strong, em, a, blockquote allowed)
- SQL injection prevented by parameterized queries (better-sqlite3 prepared statements)
- Cover image URLs must start with `https://`
- All external links in article body get `rel="noopener noreferrer" target="_blank"`
- Images get forced `alt` attribute and `loading="lazy"` for performance
- Search keyword minimum length enforced server-side (2 characters)

### CORS
- Configurable via `CORS_ORIGIN` env var
- Default: `http://localhost:5173` (Vite dev server)
- Wildcard `*` in production triggers a console warning

### Trust Proxy
- Only enabled when `NODE_ENV=production` (prevents IP spoofing in development)

### Rate Limiting
- Login: 5 attempts per minute per IP (returns 429 + retry-after)
- General API: 100 requests per minute per IP

### HTTP Headers
- Helmet sets: X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, Strict-Transport-Security, etc.

---

## 6. Data Decisions

### Category Slugs (Fixed)
Four categories, not extensible by admin in MVP:
- `xinche-fabu` — 新车发布 (New Car Releases)
- `pingce` — 评测 (Reviews)
- `xingye-xinwen` — 行业新闻 (Industry News)
- `jishu` — 技术 (Technology)

### Excerpt Auto-Generation
If an article is created without an explicit excerpt, the first 150 characters of the sanitized body (plain text, whitespace-normalized) are used.

### Article Status
- `draft`: Not visible on public endpoints
- `published`: Visible on all public listing and detail endpoints
- Changing status from `published` to `draft` effectively unpublishes the article

### Pagination
- Default: 10 articles per page
- Maximum: 50 per page
- Client specifies `page` (1-based) and `pageSize`
- Response includes `pagination` object with `page`, `pageSize`, `total`, `totalPages`

### Search
- Simple SQL LIKE matching against title and body
- Case-insensitive by default (SQLite LIKE is case-insensitive for ASCII)
- Keywords shorter than 2 characters ignored (client-side guidance per AC-4.3 edge case)

---

## 7. Error Response Format

All errors follow a consistent structure:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "人类可读的中文错误消息",
    "details": [
      { "field": "title", "message": "标题不能为空" }
    ]
  }
}
```

Error codes: `VALIDATION_ERROR`, `UNAUTHORIZED`, `TOKEN_EXPIRED`, `INVALID_TOKEN`, `INVALID_CREDENTIALS`, `NOT_FOUND`, `RATE_LIMIT_EXCEEDED`, `INTERNAL_ERROR`

---

## 8. Seed Data

The seed script creates 17 articles:
- 15 published articles spanning all 4 categories, with dates from 2026-06-04 to 2026-06-18
- 2 draft articles (not visible to public)
- Content covers automotive news topics: new car releases, reviews, industry news, technology
- All body content is rich HTML with headings, paragraphs
- Cover images use Unsplash URLs

---

## 9. Running the Backend

```bash
cd src/backend

# Install dependencies
npm install

# Run database migration
npm run migrate

# Seed sample data
npm run seed

# Start server
npm start

# Run tests
npm test
```

Server runs on `http://localhost:3000`.

Default admin username: `admin`. Password is set via `ADMIN_PASSWORD` env var (hashed on startup with bcrypt). For local development, copy `.env` and configure credentials there.

## 10. Post-Review Security Fixes (2026-06-20)

The following issues were addressed after code review and security audit:

| # | Severity | Issue | Resolution |
|---|----------|-------|-------------|
| 1 | CRITICAL | JWT secret hardcoded default | Generate strong random secret at startup if `JWT_SECRET` not set; log warning |
| 2 | CRITICAL | Admin password in plain text | bcrypt hashing with `bcryptjs`; only hash stored in memory; plain text removed from logs |
| 3 | HIGH | Missing validation on PUT route | Added `validate(createArticleValidations)` middleware to PUT `/api/admin/articles/:id` |
| 4 | HIGH | Published articles with empty body | Server-side check rejects publishing with empty/missing body (create + update) |
| 5 | MEDIUM | CORS origin wildcard `*` | Default changed to `http://localhost:5173`; configurable via `CORS_ORIGIN` |
| 6 | MEDIUM | Unconditional `trust proxy` | Gated behind `NODE_ENV=production` check |
| 7 | MEDIUM | No backend test script | Added `npm test` using Node.js built-in test runner; tests for config, sanitize utilities |
| - | MEDIUM | Search keyword minLength not enforced | Added `.isLength({ min: 2 })` validation to `q` query parameter |
| - | - | `loading="lazy"` missing from images | Added `loading` to img allowedAttributes in sanitize config |
