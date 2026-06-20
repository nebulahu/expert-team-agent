# Backend Test Plan

## Car News Vertical Website (汽车新闻垂类网站)

---

## 1. Test Strategy

### Approach
- **Unit Tests**: Domain logic in models, utility functions
- **Integration Tests**: API endpoints with real SQLite database, HTTP requests
- **Test Runner**: Mocha + Chai (recommended; not yet executed — tests are specified here for QA phase to implement)

### Test Environment
- SQLite in-memory or temp file for isolation
- Environment variables set to test values
- Database migrations run before each test suite, rolled back after

### Coverage Targets
- 100% of API endpoints covered
- 100% of acceptance criteria mapped to tests
- Core business logic (article model, sanitization, auth): 90%+

---

## 2. Test Cases by API Endpoint

### 2.1 Health Check

| ID | Description | Method | Expected Status | Expected Body |
|---|---|---|---|---|
| H-1 | Health endpoint returns ok | GET /api/health | 200 | `{ status: "ok", timestamp: "...", version: "1.0.0" }` |

---

### 2.2 Categories

| ID | Description | Method | Expected Status | Expected Body |
|---|---|---|---|---|
| C-1 | List all categories | GET /api/categories | 200 | `data` array with 4 items, each having `slug`, `name`, `description` |
| C-2 | Category slugs are correct | GET /api/categories | 200 | Slugs: `xinche-fabu`, `pingce`, `xingye-xinwen`, `jishu` |
| C-3 | Category names are in Chinese | GET /api/categories | 200 | Names: `新车发布`, `评测`, `行业新闻`, `技术` |

---

### 2.3 Public Articles — Listing

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| AL-1 | AC-1.1 | List published articles (default) | GET /api/articles | 200 | Returns only `status: "published"` articles; sorted by publish_date DESC |
| AL-2 | AC-1.1 | List articles by category | GET /api/articles?category=xinche-fabu | 200 | All returned articles have `category: "xinche-fabu"` |
| AL-3 | AC-1.2 | Empty category returns empty list | GET /api/articles?category=jishu (if no articles seeded with jishu) | 200 | `data: []`, `pagination.total: 0` |
| AL-4 | AC-1.4 | Non-existent category slug | GET /api/articles?category=invalid | 400 | Error with code VALIDATION_ERROR |
| AL-5 | AC-8.1 | Pagination with 10 per page default | GET /api/articles | 200 | Response includes `pagination` with `page`, `pageSize: 10`, `total`, `totalPages` |
| AL-6 | AC-8.1 | Pagination returns partial page | GET /api/articles?pageSize=5&page=1 | 200 | `data.length <= 5` |
| AL-7 | AC-8.3 | Page parameter works | GET /api/articles?page=2&pageSize=5 | 200 | `pagination.page: 2` |
| AL-8 | AC-8.4 (edge) | Page 999 returns empty (or last page) | GET /api/articles?page=999 | 200 | `data: []` or redirect behavior handled by frontend |
| AL-9 | AC-6.1 | Filter by category only | GET /api/articles?category=pingce | 200 | All returned articles have category pingce |
| AL-10 | AC-6.2 | Filter by date range | GET /api/articles?dateFrom=2026-06-10&dateTo=2026-06-15 | 200 | All returned articles have publish_date between 06-10 and 06-15 |
| AL-11 | AC-6.3 | Filter by category + date range | GET /api/articles?category=jishu&dateFrom=2026-06-01&dateTo=2026-06-10 | 200 | Articles match both category and date range |
| AL-12 | AC-6.4 edge | dateFrom > dateTo returns error | GET /api/articles?dateFrom=2026-06-20&dateTo=2026-06-01 | 400 | Error message: "开始日期不能晚于结束日期" |

---

### 2.4 Public Articles — Search

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| AS-1 | AC-4.1 | Search by title keyword | GET /api/articles?q=宝马 | 200 | Returns articles with "宝马" in title |
| AS-2 | AC-4.2 | Search by body keyword | GET /api/articles?q=固态电池 | 200 | Returns articles with "固态电池" in body |
| AS-3 | AC-4.3 | No results search | GET /api/articles?q=飞行汽车 | 200 | `data: []`, `pagination.total: 0` |
| AS-4 | AC-4.4 | Empty search returns all | GET /api/articles?q= | 200 | Returns all published articles |
| AS-5 | AC-4.4 edge | Whitespace-only search | GET /api/articles?q=   | 200 | Returns all published articles |
| AS-6 | AC-4.4 edge | Search + category filter | GET /api/articles?q=宝马&category=xinche-fabu | 200 | Articles match both keyword and category |
| AS-7 | AC-4.4 edge | Search + date filter | GET /api/articles?q=宝马&dateFrom=2026-06-01&dateTo=2026-06-20 | 200 | Articles match keyword and date range |

---

### 2.5 Public Articles — Detail

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| AD-1 | AC-2.1 | Get published article | GET /api/articles/1 | 200 | Full detail with `title`, `body`, `author`, `category`, `publishDate`, `coverImageUrl` |
| AD-2 | AC-2.3 | Non-existent article | GET /api/articles/99999 | 404 | Error: "文章不存在或已下架" |
| AD-3 | AC-2.4 | Draft article not accessible | GET /api/articles/16 (draft) | 404 | Error: not found (drafts hidden from public) |
| AD-4 | AC-2.2 | Article with null cover image | GET /api/articles/:draft-id (if draft has no image) | 404 | N/A (drafts hidden); publish an article with null coverImageUrl and verify it returns `coverImageUrl: null` |
| AD-5 | — | Invalid article ID format | GET /api/articles/abc | 404 | Error: "文章不存在或已下架" |

---

### 2.6 Related Articles

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| RA-1 | AC-10.1 | Related articles for a published article | GET /api/articles/1/related | 200 | Up to 5 articles from same category, excluding article 1 |
| RA-2 | AC-10.2 | No related articles when only one in category | GET /api/articles/:id (only article in its category) | 200 | `data: []` |
| RA-3 | AC-10.2 | Non-existent article returns 404 | GET /api/articles/99999/related | 404 | Error response |
| RA-4 | — | Draft article returns 404 | GET /api/articles/16/related | 404 | Error: "文章不存在或已下架" |

---

### 2.7 Authentication

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| AU-1 | AC-3.4 | Valid login | POST /api/auth/login with correct credentials | 200 | `data.token` (JWT string), `data.username`, `data.expiresAt` |
| AU-2 | AC-3.4 | Invalid password | POST /api/auth/login with wrong password | 401 | Error: "用户名或密码错误" |
| AU-3 | AC-3.4 | Invalid username | POST /api/auth/login with non-existent user | 401 | Error: "用户名或密码错误" |
| AU-4 | AC-3.4 | Empty username | POST /api/auth/login with missing username | 400 | Validation error: "请输入用户名" |
| AU-5 | AC-3.4 | Empty password | POST /api/auth/login with missing password | 400 | Validation error: "请输入密码" |
| AU-6 | AC-3.4 | Rate limit exceeded | POST /api/auth/login 6 times in 1 minute | 429 | Error with code RATE_LIMIT_EXCEEDED, retryAfterSeconds |
| AU-7 | US-3 | Get current user with valid token | GET /api/auth/me with valid Bearer token | 200 | `data.username`, `data.role: "editor"` |
| AU-8 | AC-3.4 | Get current user without token | GET /api/auth/me | 401 | Error: "请先登录后再访问" |
| AU-9 | AC-3.4 | Get current user with expired token | GET /api/auth/me with expired JWT | 401 | Error: "登录已过期，请重新登录" |
| AU-10 | AC-3.4 | Get current user with malformed token | GET /api/auth/me with invalid JWT | 401 | Error: "认证无效，请重新登录" |
| AU-11 | AC-3.4 | Wrong auth scheme (not Bearer) | GET /api/auth/me with `Basic` header | 401 | Error: "认证格式错误" |

---

### 2.8 Admin — List Articles

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| AM-1 | AC-11.1 | List all articles (with drafts) | GET /api/admin/articles | 200 | Includes articles with `status: "draft"` |
| AM-2 | AC-11.2 | Sort by publish date | GET /api/admin/articles?sortBy=publishDate&sortOrder=desc | 200 | Articles sorted descending by publish_date |
| AM-3 | AC-11.3 | Sort by category | GET /api/admin/articles?sortBy=category&sortOrder=asc | 200 | Articles grouped by category, alphabetical |
| AM-4 | AC-11.4 | Filter by status | GET /api/admin/articles?status=draft | 200 | Only draft articles returned |
| AM-5 | — | Pagination | GET /api/admin/articles?page=1&pageSize=5 | 200 | `pagination` included, `pageSize: 5` |
| AM-6 | — | Empty database | GET /api/admin/articles (after clearing data) | 200 | `data: []`, `pagination.total: 0` |
| AM-7 | AC-3.4 | Unauthenticated access | GET /api/admin/articles without token | 401 | Error: "请先登录后再访问" |

---

### 2.9 Admin — Create Article

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| ACr-1 | AC-3.1 | Create published article | POST /api/admin/articles with valid data and status=published | 201 | `message: "文章发布成功"`, article in DB with status published |
| ACr-2 | AC-3.2 | Create draft article | POST /api/admin/articles with valid data and status=draft | 201 | `message: "草稿已保存"`, article in DB with status draft |
| ACr-3 | AC-3.3 | Missing title | POST /api/admin/articles without title | 400 | Error detail: `{ field: "title", message: "标题不能为空" }` |
| ACr-4 | AC-3.3 | Missing category | POST /api/admin/articles without category | 400 | Error detail: `{ field: "category", message: "请选择分类" }` |
| ACr-5 | AC-3.4 | Unauthenticated create | POST /api/admin/articles without token | 401 | Error: "请先登录后再访问" |
| ACr-6 | AC-3.3 | Title too long (>200 chars) | POST /api/admin/articles with 201-char title | 400 | Validation error on title |
| ACr-7 | AC-3.3 edge | Invalid cover image URL | POST /api/admin/articles with `http://...` URL | 400 | Cover image validation error |
| ACr-8 | AC-3.3 edge | Body exceeds 100K chars | POST /api/admin/articles with oversized body | 400 | Validation error on body |
| ACr-9 | AC-3.3 edge | Invalid category | POST /api/admin/articles with category="invalid" | 400 | Validation error on category |
| ACr-10 | — | Auto-generated excerpt | POST /api/admin/articles without excerpt | 201 | Created article has auto-generated excerpt (first 150 chars of body) |
| ACr-11 | — | Default author | POST /api/admin/articles without author | 201 | Created article has author="编辑团队" |
| ACr-12 | — | Default publish date | POST /api/admin/articles without publishDate | 201 | Created article has today's date |

---

### 2.10 Admin — Get Article

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| AG-1 | — | Get published article (admin) | GET /api/admin/articles/1 | 200 | Full article data |
| AG-2 | — | Get draft article (admin) | GET /api/admin/articles/16 | 200 | Full article data with status=draft |
| AG-3 | AC-7.4 | Get non-existent article | GET /api/admin/articles/99999 | 404 | Error: "文章不存在" |
| AG-4 | AC-3.4 | Unauthenticated access | GET /api/admin/articles/1 without token | 401 | Error: "请先登录后再访问" |

---

### 2.11 Admin — Update Article

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| AUd-1 | AC-7.1 | Update title and category | PUT /api/admin/articles/1 with new title and category | 200 | Article updated, `message: "文章更新成功"` |
| AUd-2 | AC-7.2 | Change draft to published | PUT /api/admin/articles/16 with status=published | 200 | Article status changed; now accessible via public endpoint |
| AUd-3 | AC-7.2 | Change published to draft | PUT /api/admin/articles/1 with status=draft | 200 | Article unpublished; returns 404 on public endpoint |
| AUd-4 | AC-7.3 | Update with empty title | PUT /api/admin/articles/1 with title="" | 400 | Validation error on title |
| AUd-5 | AC-7.4 | Update non-existent article | PUT /api/admin/articles/99999 | 404 | Error: "文章不存在" |
| AUd-6 | AC-3.4 | Unauthenticated update | PUT /api/admin/articles/1 without token | 401 | Error: "请先登录后再访问" |
| AUd-7 | AC-7.3 edge | Partial update (only title) | PUT /api/admin/articles/1 with only title | 200 | Only title changed, other fields preserved |
| AUd-8 | — | Update with null cover image | PUT /api/admin/articles/1 with coverImageUrl=null | 200 | coverImageUrl set to null |

---

### 2.12 Admin — Delete Article

| ID | Acceptance Criteria | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|---|
| ADl-1 | AC-9.1 | Delete existing article | DELETE /api/admin/articles/2 | 200 | `message: "文章已成功删除"` |
| ADl-2 | AC-9.3 | Delete already deleted article | DELETE /api/admin/articles/2 (again) | 404 | Error: "文章不存在或已被删除" |
| ADl-3 | AC-9.3 | Delete non-existent article | DELETE /api/admin/articles/99999 | 404 | Error: "文章不存在或已被删除" |
| ADl-4 | AC-9.4 | Unauthenticated delete | DELETE /api/admin/articles/1 without token | 401 | Error: "请先登录后再访问" |
| ADl-5 | — | Deleted article not in listings | After delete, GET /api/articles | 200 | Deleted article not in results |
| ADl-6 | — | Deleted article not accessible | After delete, GET /api/articles/:deleted-id | 404 | Error: "文章不存在或已下架" |

---

### 2.13 Error Handling

| ID | Description | Method | Expected Status | Assertions |
|---|---|---|---|---|
| EH-1 | Unknown API route | GET /api/nonexistent | 404 | Error: "请求的接口不存在" |
| EH-2 | Malformed JSON body | POST /api/auth/login with invalid JSON | 400 | Error response (Express default or custom) |
| EH-3 | Missing Content-Type | POST /api/admin/articles without Content-Type header | 400 | Error response |

---

## 3. Acceptance Criteria Coverage Matrix

| Acceptance Criteria | Test Cases |
|---|---|
| AC-1.1 Category page displays articles | AL-1, AL-2 |
| AC-1.2 Empty category state | AL-3 |
| AC-1.4 Category server error | EH-1 (extend to simulate DB error) |
| AC-2.1 Article detail display | AD-1 |
| AC-2.2 Missing cover image | AD-4 |
| AC-2.3 Non-existent article | AD-2 |
| AC-2.4 Rich text safety | (Backend handles via sanitize-html; test via AS-3 by checking script tag removal) |
| AC-3.1 Create published article | ACr-1 |
| AC-3.2 Create draft | ACr-2 |
| AC-3.3 Missing required fields | ACr-3, ACr-4 |
| AC-3.4 Unauthenticated create | ACr-5, AU-8 |
| AC-4.1 Search by title | AS-1 |
| AC-4.2 Search by body | AS-2 |
| AC-4.3 No search results | AS-3 |
| AC-4.4 Empty search | AS-4, AS-5 |
| AC-6.1 Single category filter | AL-9 |
| AC-6.2 Date range filter | AL-10 |
| AC-6.3 Combined filter | AL-11 |
| AC-6.4 dateFrom > dateTo | AL-12 |
| AC-7.1 Update title + category | AUd-1 |
| AC-7.2 Draft to published | AUd-2 |
| AC-7.3 Invalid update data | AUd-4 |
| AC-7.4 Non-existent article update | AUd-5 |
| AC-8.1 Pagination with 10/page | AL-5 |
| AC-8.2 Previous/Next | AL-7 (backend provides page data, frontend handles button logic) |
| AC-8.3 Page parameter | AL-7 |
| AC-8.4 Single page hides pagination | (Frontend checks pagination.totalPages <= 1) |
| AC-9.1 Delete with confirmation | ADl-1 |
| AC-9.2 Cancel delete | (Frontend concern) |
| AC-9.3 Already deleted | ADl-2 |
| AC-9.4 Unauthenticated delete | ADl-4 |
| AC-10.1 Related articles | RA-1 |
| AC-10.2 No related articles | RA-2 |
| AC-10.3 Related article links | (Frontend concern) |
| AC-11.1 Admin list with status | AM-1 |
| AC-11.2 Sort by date | AM-2 |
| AC-11.3 Sort by category | AM-3 |
| AC-11.4 Empty admin list | AM-6 |

---

## 4. Security Test Cases

| ID | Description | Expected Result |
|---|---|---|
| S-1 | XSS in article body (`<script>alert(1)</script>`) | Script tag removed by sanitize-html |
| S-2 | XSS in article title | Title stored as plain text (no HTML rendering in title field) |
| S-3 | SQL injection in search query | Input escaped; no SQL error or unexpected results |
| S-4 | SQL injection in category parameter | Validation rejects non-enum values (400) |
| S-5 | JWT without signature (alg=none) | Token rejected by jsonwebtoken library |
| S-6 | Token from different secret | Token rejected with 401 |
| S-7 | Extremely large request body (>1MB) | Rejected by Express body parser limit |
| S-8 | Cover image URL not https | Validation rejects with 400 |

---

## 5. Performance Test Cases

| ID | Description | Threshold | Method |
|---|---|---|---|
| P-1 | List articles (no filters, 1000 articles) | < 500ms | Load test with seeded data |
| P-2 | Search by keyword (1000 articles) | < 500ms | Index on title/body? (MVP uses LIKE, acceptable for < 10K articles) |
| P-3 | Get single article | < 100ms | Primary key lookup |
| P-4 | Create article | < 200ms | Single INSERT operation |

---

## 6. Test Execution Notes

- All tests should run against a fresh database (migrate + seed before each suite)
- Admin tests require a valid JWT token obtained from login
- Test the sanitize utility separately with known XSS payloads
- The frontend handles the confirmation dialog for delete (AC-9.2); backend only implements the actual deletion
- Pagination "Previous/Next disabled" and "single page hides pagination" are frontend concerns based on `pagination` data the backend provides
