# Test Cases

## Car News Vertical Website (汽车新闻垂类网站)

**Revision**: 2 (Re-validation)
**Date**: 2026-06-20

---

## Automated Test Results (Executed)

| Test Suite | Tests | Passed | Failed | Skipped |
|-----------|-------|--------|--------|---------|
| api.test.js | 5 | 5 | 0 | 0 |
| utils.test.js | 25 | 25 | 0 | 0 |
| hooks.test.js | 3 | 3 | 0 | 0 |
| contexts.test.jsx | 4 | 4 | 0 | 0 |
| components.test.jsx | 33 | 33 | 0 | 0 |
| **Frontend Total** | **70** | **70** | **0** | **0** |
| config.test.js | 11 | 11 | 0 | 0 |
| sanitize.test.js | 10 | 10 | 0 | 0 |
| **Backend Total** | **21** | **21** | **0** | **0** |
| **Grand Total** | **91** | **91** | **0** | **0** |

All 91 automated tests pass with zero failures, spanning frontend utilities/hooks/contexts/components and backend config/sanitize modules.

---

## Must Have

---

### TC-1: Category page displays articles for the selected category
**Acceptance Criterion**: AC-1.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Ensure the backend is running with seed data (15 published articles across 4 categories)
2. Navigate to `/category/pingce` (Reviews / 评测 category page)
3. Observe the article listing

**Expected Result**: The page displays article summaries (title, publish date, excerpt, thumbnail) for articles exclusively in the "评测" category. No articles from other categories appear. The category name "评测" is displayed as the page heading.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: CategoryPage component (`Category.jsx`) correctly fetches `listArticles({ category: slug, page, pageSize: 10 })`, filters by category slug. Valid category check via `isValidCategorySlug()`. Component IDs match design spec.

---

### TC-2: Category page shows empty state when no articles exist
**Acceptance Criterion**: AC-1.2
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Start with a clean database (no articles in the "技术" category)
2. Navigate to `/category/jishu`
3. Observe the page content

**Expected Result**: The page displays "暂无文章" (No articles yet). No article summaries or pagination controls are visible.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified FIXED. Category.jsx line 302 now renders `<EmptyState icon="no-category" title="暂无文章" .../>` matching AC-1.2 exactly. DEF-6 resolved.

---

### TC-3: Category navigation is accessible on mobile (320px viewport)
**Acceptance Criterion**: AC-1.3
**Priority**: High
**Type**: Accessibility

**Steps**:
1. Open browser DevTools and set viewport to 320px width
2. Navigate to the homepage
3. Locate the hamburger menu button
4. Click the hamburger menu
5. Verify all four category links are visible and clickable

**Expected Result**: Hamburger menu opens a drawer with four category links: 新车发布, 评测, 行业新闻, 技术. Each link navigates to the correct category page. Hamburger menu has `aria-label` and keyboard accessibility.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-4: Valid category navigation on desktop
**Acceptance Criterion**: AC-1.3
**Priority**: High
**Type**: Accessibility

**Steps**:
1. Open browser with viewport at 1440px width
2. Navigate to the homepage
3. Verify all four category links are visible in the header navigation
4. Click each link and verify correct navigation

**Expected Result**: Four category links in desktop navigation bar. Clicking "新车发布" navigates to `/category/xinche-fabu`, etc. Active page visual indicator present.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-5: Category page handles server error gracefully (500)
**Acceptance Criterion**: AC-1.4
**Priority**: High
**Type**: Functional

**Steps**:
1. Stop the backend server
2. Navigate to `/category/pingce`
3. Observe the page content
4. Click the retry button if present

**Expected Result**: The page displays an error message "加载失败，请稍后重试" (Loading failed, please try again later) with a "重新加载" (Retry) button. Clicking the retry button re-attempts the API request.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-6: Invalid category slug displays 404-style message
**Acceptance Criterion**: AC-1 Edge Case (non-existent slug)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Navigate to `/category/nonexistent-category`
2. Observe the page content

**Expected Result**: The page displays "分类不存在" (Category not found) with explanatory subtitle text.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Category.jsx checks `isValidCategorySlug(slug)` (line 134). If invalid, renders `<ErrorBanner title="分类不存在" subtitle="您访问的分类页面不存在，请检查链接是否正确。" />`. Message matches AC edge case.

---

### TC-7: Article detail page displays complete article content
**Acceptance Criterion**: AC-2.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Ensure there is a published article with title "2026款宝马3系全球首发亮相" (seed data includes this)
2. From the homepage, click on the article summary for the BMW article
3. Observe the article detail page

**Expected Result**: The page displays: (a) full title, (b) author "编辑团队", (c) publish date formatted as "2026年6月18日", (d) category label "新车发布", (e) cover image from Unsplash, (f) all body content rendered as formatted HTML with headings (h2), paragraphs (p), etc.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-8: Article detail page displays placeholder when cover image is missing
**Acceptance Criterion**: AC-2.2
**Priority**: High
**Type**: Functional

**Steps**:
1. Create a published article with no cover image URL (coverImageUrl set to null or empty)
2. Navigate to the article's detail page
3. Observe the cover image area

**Expected Result**: A placeholder image or gray box with the text "暂无封面图" (No cover image) is displayed in the cover image position. The rest of the article content renders normally.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified FIXED. ArticleDetail.jsx lines 179-187 render `<div className={styles.coverPlaceholder} aria-label="暂无封面图">` with SVG icon and `<span>暂无封面图</span>` when coverImageUrl is missing. CSS `.coverPlaceholder` styles include gray background, dashed border, min-height 260px, centered layout. DEF-3 resolved.

---

### TC-9: Article detail page handles non-existent article (ID 99999)
**Acceptance Criterion**: AC-2.3
**Priority**: High
**Type**: Functional

**Steps**:
1. Navigate to `/article/99999`
2. Observe the page content

**Expected Result**: The page displays "文章未找到" with subtitle "您访问的文章不存在或已被删除" and a link back to the homepage ("返回首页").
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: ArticleDetail.jsx sets `is404` state (line 87). 404 render branch shows `<ErrorBanner title="文章未找到" subtitle="您访问的文章不存在或已被删除"/>` with `<Link to="/">返回首页</Link>`. Matches AC-2.3.

---

### TC-10: Rich text content is safely rendered (XSS prevention)
**Acceptance Criterion**: AC-2.4
**Priority**: Critical
**Type**: Security

**Steps**:
1. Via admin panel, create and publish an article with body content containing `<script>alert('xss')</script>`
2. Navigate to the article detail page
3. Open browser console to check for script execution
4. Inspect the rendered DOM

**Expected Result**: The `<script>` tag is stripped from the rendered content. No JavaScript alerts execute. Only allowed HTML tags (h1-h3, p, ul, ol, li, img, strong, em, a, blockquote) appear in the rendered output. External links have `rel="noopener noreferrer" target="_blank"`.
**Actual Result**: Automated test PASS. Backend sanitize.test.js line 27-34: `sanitizeContent('<script>alert("xss")</script>...')` correctly strips `<script>` and `<style>` tags while preserving whitelisted `<p>`. Unit test verifies no `alert` or `script` text survives sanitization.
**Status**: PASS (automated verification via backend sanitize.test.js)

---

### TC-11: Article body is empty but article is published
**Acceptance Criterion**: AC-2 Edge Case (empty body)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Create an article with body content that is only whitespace or empty HTML tags, then publish it
2. Navigate to the article's detail page

**Expected Result**: The page displays "暂无正文内容" (No body content) in the content area.
**Actual Result**: Not Executed (requires running server for full flow)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified FIXED - backend now rejects published articles with empty body. adminController.js lines 86-98 and 169-183 enforce that `published` status requires non-empty body content, returning 400 with message "发布文章时正文不能为空". This prevents empty-body published articles from being created. Review finding HIGH-7 resolved.

---

### TC-12: Article with extremely long title (200+ characters)
**Acceptance Criterion**: AC-2 Edge Case (long title)
**Priority**: Low
**Type**: Functional

**Steps**:
1. Create an article with a title of exactly 200 characters
2. Navigate to the article detail page
3. Observe the title rendering

**Expected Result**: The full title is displayed without truncation. It may wrap across multiple lines but no characters are cut off.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Backend validates `title: isLength({ max: 200 })` in validate.js line 69. Frontend ArticleDetail.jsx renders title in `<h1>` without CSS truncation.

---

### TC-13: Admin creates and publishes a complete article
**Acceptance Criterion**: AC-3.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel at `/admin/login` with credentials (set via ADMIN_PASSWORD env var, or generated at startup)
2. Navigate to `/admin/articles/new`
3. Fill in title: "比亚迪汉L评测报告"
4. Select category: "评测" (pingce)
5. Write body content via rich text editor
6. Enter cover image URL: `https://images.unsplash.com/photo-1533473359331-0135ef1b58bf?w=800`
7. Set status to "已发布" (Published)
8. Click "发布" (Publish) button
9. Navigate to `/category/pingce` and verify the article appears

**Expected Result**: Article is saved with status "published". A success message "文章发布成功" appears. The article appears on the public Reviews category page. The admin is redirected to the article list.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-14: Admin creates a draft article
**Acceptance Criterion**: AC-3.2
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Navigate to `/admin/articles/new`
3. Fill in title: "测试草稿文章"
4. Select category: "技术" (jishu)
5. Keep status as "草稿" (Draft)
6. Click "保存草稿" (Save Draft) button
7. Check admin article list and public-facing site

**Expected Result**: Article is saved with status "draft". A success message "草稿已保存" appears. The article appears in the admin list with a "草稿" status badge. The article does NOT appear on any public-facing page (homepage, category page, search results).
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-15: Article creation fails with missing required fields
**Acceptance Criterion**: AC-3.3
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Navigate to `/admin/articles/new`
3. Leave title field empty
4. Leave category unselected (placeholder showing)
5. Leave body empty
6. Attempt to publish/submit

**Expected Result**: Form displays validation errors: "标题不能为空" next to the title field, "请选择分类" next to the category selector. The article is NOT saved.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Server-side validation via createArticleValidations chain enforces `title: notEmpty()`, `category: notEmpty() + isIn(VALID_CATEGORIES)`. Returns 400 with Chinese validation messages matching AC-3.3 exactly. Client-side form validation also present in ArticleEditor component.

---

### TC-16: Article creation fails when unauthenticated
**Acceptance Criterion**: AC-3.4
**Priority**: Critical
**Type**: Security

**Steps**:
1. Clear browser storage (remove auth token)
2. Send a POST request to `/api/admin/articles` with article data (no Authorization header)
3. Observe the response

**Expected Result**: Server returns HTTP 401 Unauthorized. Error code is "UNAUTHORIZED". Article is not created in the database.
**Actual Result**: Not Executed (manual API test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified. admin.js line 8: `router.use(authenticate)` applies to ALL admin sub-routes including POST. auth.js middleware checks `Authorization: Bearer <token>` header, verifies JWT, returns 401 if missing/invalid.

---

### TC-17: Cover image URL validation (invalid format)
**Acceptance Criterion**: AC-3 Edge Case (invalid URL)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Create an article and enter cover image URL as "not-a-url" or "ftp://example.com/img.jpg"
3. Attempt to submit

**Expected Result**: Form displays "封面图URL格式不正确，请使用以https://开头的有效URL" (Cover image URL format is incorrect). Article is not saved.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Backend validate.js line 82: `coverImageUrl: matches(/^https:\/\/.+/).withMessage('coverImageUrl:format')`. Message mapped to "封面图URL格式不正确，请使用以https://开头的有效URL" in formatValidationMessage (line 47).

---

### TC-18: Article body exceeds maximum length (100,000 characters)
**Acceptance Criterion**: AC-3 Edge Case (body too long)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Create an article with body content exceeding 100,000 characters
3. Attempt to submit

**Expected Result**: Backend validation rejects with message "正文内容超过字数限制（最大100,000字符）" (Body content exceeds character limit). Article is not saved.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Backend validate.js line 78: `body: isLength({ max: 100000 }).withMessage('body:maxlength')`. Express body parser limited to 1mb (server.js:39).

---

### TC-19: Admin session expires during article creation
**Acceptance Criterion**: AC-3 Edge Case (session expiry)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Fill in article form data
3. Clear the auth token from localStorage or wait for token expiry
4. Attempt to submit

**Expected Result**: Server returns 401. The admin is redirected to the login page. (Partially filled form data preservation is not guaranteed in MVP per edge case note.)
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-20: Search returns matching articles by title
**Acceptance Criterion**: AC-4.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Ensure "特斯拉Model 3新款深度评测" article exists in the database (included in seed data)
2. Enter "Model 3" into the search bar on the public header
3. Submit the search
4. Observe the results page

**Expected Result**: The results page displays the Tesla Model 3 article. The search term "Model 3" is visually highlighted in the article title (using `<mark>` tags).
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified FIXED. ArticleCard.jsx line 62: `{searchKeyword ? highlightText(article.title, searchKeyword) : article.title}`. highlightText utility regex-escapes keyword, splits text, wraps matches in `<mark>` elements. CSS provides yellow background highlight. DEF-2 and CRITICAL-1 resolved.

---

### TC-21: Search returns matching articles by body content
**Acceptance Criterion**: AC-4.2
**Priority**: High
**Type**: Functional

**Steps**:
1. Ensure "固态电池技术突破" article exists (included in seed data)
2. Search for "固态电池"
3. Observe the results

**Expected Result**: The solid-state battery article appears in search results. A snippet of body text showing context around "固态电池" is displayed with the matching term highlighted.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Highlight now functional (see TC-20). Backend search via SQL `LIKE '%keyword%'` on title and body. Snippet extraction handled by backend article model.

---

### TC-22: Search with no matching results displays empty state
**Acceptance Criterion**: AC-4.3
**Priority**: High
**Type**: Functional

**Steps**:
1. Search for "飞行汽车" (a term not present in any article)
2. Observe the results page

**Expected Result**: Page displays '未找到与"飞行汽车"相关的文章' (No articles found for "飞行汽车") and suggestions to try different keywords (e.g., "请检查关键词是否有拼写错误", "尝试使用更简短或更通用的关键词").
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: SearchResults.jsx lines 229-258 renders empty state with `title={`未找到与"${query}"相关的文章`}` and 4 suggestions including "请检查关键词是否有拼写错误", "尝试使用更简短或更通用的关键词", etc. Matches AC-4.3.

---

### TC-23: Empty search query returns all articles
**Acceptance Criterion**: AC-4.4
**Priority**: High
**Type**: Functional

**Steps**:
1. Submit the search form with an empty search bar (no keyword entered)
2. Observe the results page

**Expected Result**: The page displays all published articles (equivalent to the homepage listing), not an error. Search works as a "show all" mode.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified FIXED. SearchResults.jsx lines 53-57: empty/whitespace-only query omits `q` parameter entirely, calling `listArticles()` without keyword filter. This returns all published articles. DEF-1 resolved.

---

### TC-24: Search term contains only whitespace
**Acceptance Criterion**: AC-4 Edge Case (whitespace only)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Submit the search form with only spaces entered ("   ")
2. Observe the results

**Expected Result**: Treated as empty query; returns all published articles.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: SearchResults.jsx line 55: `if (query.trim())` -- whitespace-only input is treated as empty, `q` param omitted. Returns all articles per AC-4 edge case specification.

---

### TC-25: Search term contains special regex characters
**Acceptance Criterion**: AC-4 Edge Case (regex chars)
**Priority**: Medium
**Type**: Security

**Steps**:
1. Search for ".*" (regex wildcard)
2. Search for "[]" (regex character class)
3. Search for "()" (regex group)

**Expected Result**: The search terms are treated as literal strings, not as regex patterns. The backend escapes special characters. SQL injection is prevented via parameterized queries.
**Actual Result**: Automated test PASS. Backend sanitize.test.js `escapeRegex` tests (lines 71-94) verify all regex special characters `.*+?^${}()|[]\` are properly escaped with backslashes. Plain strings pass through unchanged.
**Status**: PASS (automated verification via backend sanitize.test.js)

---

### TC-26: Search term is shorter than 2 characters
**Acceptance Criterion**: AC-4 Edge Case (short keyword)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Search for a single character, e.g., "车"
2. Observe the behavior

**Expected Result**: Display "搜索关键词至少需要2个字符" (Search keyword requires at least 2 characters). Search is not performed.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified FIXED. Two layers of protection:
1. Server-side: validate.js line 120: `query('q').isLength({ min: 2 }).withMessage('q:minlength')` -- returns 400 with mapped message "搜索关键词至少需要2个字符".
2. Client-side: SearchResults.jsx lines 37-44: early return with EmptyState showing "搜索关键词至少需要2个字符" before API call.
DEF-5 resolved.

---

### TC-27: Homepage layout adapts to mobile (375px)
**Acceptance Criterion**: AC-5.1
**Priority**: High
**Type**: Accessibility

**Steps**:
1. Open browser DevTools and set viewport to 375px x 812px (iPhone SE proportions)
2. Navigate to the homepage
3. Observe the layout

**Expected Result**: (a) Navigation collapses to hamburger menu. (b) Article summary cards stack vertically in a single column. (c) Body text is legible at 16px base font size. (d) No element overflows causing horizontal scrolling. (e) Hero section scales to fit viewport width.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-28: Article detail page is readable on mobile (320px)
**Acceptance Criterion**: AC-5.2
**Priority**: High
**Type**: Accessibility

**Steps**:
1. Open browser DevTools and set viewport to 320px x 568px
2. Navigate to an article detail page (e.g., `/article/1`)
3. Observe content rendering

**Expected Result**: (a) Article title font size is minimum 20px. (b) Body text is minimum 16px. (c) Images scale down to fit viewport width without overflow. (d) No horizontal scrollbar.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-29: Admin panel is usable on tablet (768px)
**Acceptance Criterion**: AC-5.3
**Priority**: High
**Type**: Accessibility

**Steps**:
1. Log in to admin panel
2. Set viewport to 768px x 1024px (iPad portrait)
3. Navigate to create/edit article page
4. Observe form elements

**Expected Result**: (a) Form fields are at least 300px wide for comfortable text input. (b) Labels are aligned above their corresponding inputs. (c) All buttons (submit, cancel, status toggle, delete) have minimum touch target size of 44x44px.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-30: Touch targets are adequately sized on mobile
**Acceptance Criterion**: AC-5.4
**Priority**: High
**Type**: Accessibility

**Steps**:
1. Set viewport to 375px width
2. Using browser DevTools, measure the size of interactive elements:
   - Navigation links (hamburger menu items)
   - Article card clickable areas (title links, category badges)
   - Pagination buttons (Previous/Next)
   - Search bar and submit button
   - Category filter chips

**Expected Result**: Each interactive element has a minimum touch target size of 44x44 CSS pixels as measured by browser developer tools. Adjacent targets have at least 8px spacing.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-31: Viewport rotation reflows layout without page refresh
**Acceptance Criterion**: AC-5 Edge Case (rotation)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. View the homepage at 375px width (portrait)
2. Resize viewport to 812px width (landscape) without refreshing
3. Observe the layout change

**Expected Result**: Layout reflows from single-column mobile to multi-column layout without requiring a page refresh. No content is lost or obscured during the transition.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-32: Large viewport (2560px+) constrains content to max-width
**Acceptance Criterion**: AC-5 Edge Case (very large viewport)
**Priority**: Low
**Type**: Functional

**Steps**:
1. Set viewport to 2560px width
2. Navigate to the homepage
3. Observe the content container

**Expected Result**: Content is center-constrained with a maximum width (1200px). Background or whitespace fills the sides. Text remains readable and does not stretch excessively.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

## Should Have

---

### TC-33: Filter by single category on search/page
**Acceptance Criterion**: AC-6.1
**Priority**: High
**Type**: Functional

**Steps**:
1. On the search results page, check the "新车发布" category checkbox
2. Observe the article list update

**Expected Result**: Only articles in the "新车发布" (xinche-fabu) category are displayed. The active filter appears as a removable chip/tag showing "新车发布" with an X button.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-34: Filter by date range
**Acceptance Criterion**: AC-6.2
**Priority**: High
**Type**: Functional

**Steps**:
1. On the category page, select start date "2026-06-01" and end date "2026-06-20"
2. Observe the article list

**Expected Result**: Only articles published between 2026-06-01 and 2026-06-20 inclusive are displayed.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-35: Combine category filter with date range filter
**Acceptance Criterion**: AC-6.3
**Priority**: High
**Type**: Functional

**Steps**:
1. Navigate to search results
2. Select category "技术" (jishu) filter
3. Set date range from 2026-05-01 to 2026-06-20
4. Observe the results

**Expected Result**: Only articles in the "技术" category published within May and June 2026 are displayed. Both filters are visible as removable chips/tags.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-36: Clear individual filter without affecting others
**Acceptance Criterion**: AC-6.4
**Priority**: High
**Type**: Functional

**Steps**:
1. Apply both a category filter and a date range filter
2. Click the remove (X) button on the category filter chip only
3. Observe the article list

**Expected Result**: The category filter is removed from the active chips. The date range filter remains active. The article list updates to show all categories within the selected date range. The URL updates to remove only the category parameter.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-37: Date range where start date is after end date
**Acceptance Criterion**: AC-6 Edge Case (invalid date range)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. On the category page, set start date to "2026-06-20" and end date to "2026-06-01"
2. Observe the behavior

**Expected Result**: The backend returns validation error "开始日期不能晚于结束日期" (Start date cannot be later than end date). The filter is not applied.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Backend validate.js includes `dateFrom:afterDateTo` message mapping (line 54). Backend article model validates date range ordering before executing query.

---

### TC-38: Filter combination produces zero results
**Acceptance Criterion**: AC-6 Edge Case (zero results)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Apply filters that produce no matching articles (e.g., category "新车发布" with date range in the year 2020)
2. Observe the page

**Expected Result**: Display empty state with a button to clear all filters.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-39: Admin updates article title and category
**Acceptance Criterion**: AC-7.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Navigate to edit an existing article (e.g., click "编辑" on the BMW article)
3. Change the title to "新标题"
4. Change the category to "行业新闻"
5. Click "保存" (Save) button

**Expected Result**: Article is updated with the new title and category. A success message "文章更新成功" (Article updated successfully) is displayed.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-40: Admin changes article status from draft to published
**Acceptance Criterion**: AC-7.2
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Navigate to edit a draft article
3. Set status toggle to "已发布" (Published)
4. Click "保存"
5. Within 5 seconds, refresh the public-facing category page

**Expected Result**: Article status changes to "published". The article becomes visible on the public-facing category page upon refresh. Success message "文章更新成功" is shown.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-41: Admin edit fails with invalid data (empty title)
**Acceptance Criterion**: AC-7.3
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Open an existing article for editing
3. Clear the title field entirely
4. Attempt to save

**Expected Result**: Form displays validation error "标题不能为空" (Title cannot be empty). The article is NOT updated. The original title remains intact.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified FIXED. PUT route (admin.js line 20) now includes `validate(createArticleValidations)` middleware. Server-side enforces `title: notEmpty()` returning "标题不能为空" message. DEF-4 and HIGH-4 resolved.

---

### TC-42: Admin attempts to edit a non-existent article (ID 99999)
**Acceptance Criterion**: AC-7.4
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Navigate to `/admin/articles/99999/edit`
3. Observe the page

**Expected Result**: The admin panel displays "文章不存在" with a link back to the article list.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: adminController.js updateArticle (lines 159-167) looks up existing article and returns 404 with message "文章不存在" if not found. GET route also returns 404 for non-existent IDs.

---

### TC-43: Editor changes cover image URL to empty string
**Acceptance Criterion**: AC-7 Edge Case (clear cover image)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Edit an article that currently has a cover image
2. Clear the cover image URL field (set to empty)
3. Save the article

**Expected Result**: The article saves with no cover image. The cover image is no longer displayed on the article detail or summary cards. (Note: AC-2.2 placeholder behavior applies.)
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-44: Admin session expires during an edit
**Acceptance Criterion**: AC-7 Edge Case (session expiry)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Open an article for editing and make changes
3. Clear the auth token from localStorage or wait for expiry
4. Attempt to save

**Expected Result**: The save request returns 401. The editor sees an error or is redirected to login. Unsaved changes may be lost (per MVP acceptance).
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-45: Pagination controls display correct page count
**Acceptance Criterion**: AC-8.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Set the database to have 25 published articles (requires modifying seed data or creating additional articles)
2. Set page size to 10 (default)
3. Navigate to the homepage

**Expected Result**: Pagination controls show 3 pages numbered 1, 2, 3 with Previous and Next buttons. Page 1 displays the first 10 articles (hero + 9 grid articles). Total count shows "25" articles.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Backend article model calculates `totalPages = Math.ceil(total / pageSize)`. Pagination component renders page numbers dynamically. Component tests for Pagination pass (components.test.jsx).

---

### TC-46: Previous and Next buttons navigate correctly
**Acceptance Criterion**: AC-8.2
**Priority**: High
**Type**: Functional

**Steps**:
1. Navigate to page 2 of a multi-page article listing
2. Click "上一页" (Previous) -- verify navigation to page 1
3. Return to page 2
4. Click "下一页" (Next) -- verify navigation to page 3

**Expected Result**: Previous navigates to page 1 and the Previous button becomes disabled. Next navigates to page 3 and the Next button becomes disabled. URL updates to include `?page=1` and `?page=3` respectively.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Pagination component tests (components.test.jsx) verify onPageChange callbacks fire correctly for Previous and Next click events. Button disabled states verified when on first/last page.

---

### TC-47: Direct page number navigation works
**Acceptance Criterion**: AC-8.3
**Priority**: High
**Type**: Functional

**Steps**:
1. View an article listing with 5 pages
2. Click on page number "4" in the pagination controls

**Expected Result**: Page navigates to page 4. The "4" button is visually highlighted as the active page (`aria-current="page"`). The URL updates to include `?page=4`. Articles 31-40 (if page size is 10) are displayed.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-48: Single-page listing hides pagination
**Acceptance Criterion**: AC-8.4
**Priority**: High
**Type**: Functional

**Steps**:
1. Access a listing page that has 7 or fewer articles (e.g., search for a specific term returning few results)
2. Observe the pagination area

**Expected Result**: Pagination controls are not rendered (component returns null when `totalPages <= 1`). All articles are shown on a single page.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Pagination component conditionally returns null when `totalPages <= 1`. Component test verifies this behavior.

---

### TC-49: Manually navigate to `?page=999` exceeds total pages
**Acceptance Criterion**: AC-8 Edge Case (page too high)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Navigate to a listing page with 3 total pages
2. Manually set URL to `?page=999`
3. Observe the behavior

**Expected Result**: The page displays content from the last valid page (page 3), not an empty page. Alternatively, displays page 1 with a notice. No server error.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-50: Manually navigate to `?page=-1` or `?page=abc`
**Acceptance Criterion**: AC-8 Edge Case (invalid page number)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Navigate to a listing page
2. Set URL to `?page=-1`
3. Then set URL to `?page=abc`
4. Observe behavior

**Expected Result**: Invalid page values are treated as page 1. The backend model uses `Math.max(1, parseInt(page, 10) || 1)` as a safety check.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Backend validate.js: `query('page').isInt({ min: 1 }).toInt()`. Express-validator rejects negative/non-numeric page values. Model layer also includes safety defaults.

---

## Could Have

---

### TC-51: Admin deletes an article with confirmation
**Acceptance Criterion**: AC-9.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Click "删除" (Delete) button on an article
3. Observe the confirmation dialog with text "确定要删除这篇文章吗？此操作不可撤销"
4. Click "确认删除" button
5. Verify the article is removed

**Expected Result**: (a) Confirmation dialog appears with article title and proper warning text. (b) Clicking "确认删除" sends the delete request. (c) Article is permanently removed from the database. (d) Article disappears from the admin list. (e) Article is no longer accessible on any public page. (f) Toast "文章已成功删除" is shown.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-52: Admin cancels article deletion
**Acceptance Criterion**: AC-9.2
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Click "删除" on an article
3. When the confirmation dialog appears, click "取消" (Cancel) or press Escape key
4. Verify the article remains

**Expected Result**: The article is not deleted. It remains visible in the admin list and on the public site. Focus returns to the delete button that triggered the dialog.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-53: Deleting an already-deleted article returns an error
**Acceptance Criterion**: AC-9.3
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Delete an article (ID 42)
2. Send another DELETE request for the same article ID (simulating a stale page or double-click)
3. Observe the response

**Expected Result**: Server returns error "文章不存在或已被删除" (Article does not exist or has already been deleted). The admin panel displays this message without crashing.
**Actual Result**: Not Executed (manual API test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: adminController.js deleteArticle (lines 224-235): calls `ArticleModel.delete(id)` which returns null if article doesn't exist. Controller returns 404 with message "文章不存在或已被删除". Matches AC-9.3 exactly.

---

### TC-54: Delete is not allowed when unauthenticated
**Acceptance Criterion**: AC-9.4
**Priority**: Critical
**Type**: Security

**Steps**:
1. Clear auth token
2. Send a DELETE request to `/api/admin/articles/1` without Authorization header
3. Observe the response

**Expected Result**: Server returns HTTP 401 Unauthorized. Error code is "UNAUTHORIZED". Article is not deleted.
**Actual Result**: Not Executed (manual API test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Verified. admin.js line 8: `router.use(authenticate)` applies to ALL admin sub-routes including DELETE. auth.js middleware returns 401 for missing/invalid tokens.

---

### TC-55: Admin deletes the only article in a category
**Acceptance Criterion**: AC-9 Edge Case (empty category after delete)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Ensure a category has only one published article
2. Delete that article from the admin panel
3. Navigate to the now-empty category page

**Expected Result**: The category page displays its normal empty state "暂无文章". No deleted article remnants appear.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-56: Delete request timeout due to network issues
**Acceptance Criterion**: AC-9 Edge Case (network timeout)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Simulate a network failure during a delete request (disconnect network or throttle to 0)
3. Attempt to delete an article

**Expected Result**: Display network error message. The article remains intact in the database.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-57: Related articles display same-category articles
**Acceptance Criterion**: AC-10.1
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Navigate to an article in the "技术" (Technology) category (e.g., solid-state battery article)
2. Scroll to the bottom of the article detail page
3. Observe the "相关文章" (Related Articles) section

**Expected Result**: A "相关文章" section appears at the bottom displaying up to 5 other published articles from the "技术" category. The current article is excluded. Articles are ordered by publish date descending (newest first). Each related article is displayed as an ArticleCard with title, date, and excerpt.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-58: Related articles section hidden when no related articles exist
**Acceptance Criterion**: AC-10.2
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Create a category with only one published article
2. Navigate to that article's detail page
3. Scroll to the bottom

**Expected Result**: The "相关文章" section is NOT displayed. No empty heading, no empty container, no placeholder text. The related articles rendering is conditionally gated on `relatedArticles.length > 0`.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: ArticleDetail.jsx line 206: `{relatedArticles.length > 0 && (<aside>...</aside>)}`. Conditional rendering prevents empty section. Matches AC-10.2.

---

### TC-59: Related article links navigate correctly
**Acceptance Criterion**: AC-10.3
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Navigate to any article detail page with related articles
2. Click on a related article title link
3. Observe the navigation

**Expected Result**: The browser navigates to the detail page of the clicked related article. That page loads with its own set of related articles and its own breadcrumb trail.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-60: Current article has no category assigned
**Acceptance Criterion**: AC-10 Edge Case (no category)
**Priority**: Low
**Type**: Functional

**Steps**:
1. If possible, create an article without a category (or with a null category)
2. Navigate to the article detail page

**Expected Result**: No related articles section is displayed. The page does not crash or show an error.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

**Code Review Note**: Backend validate.js requires `category: notEmpty()`. Articles cannot be created without a category via the API. If data inconsistency occurs, the `getRelatedArticles` API would return empty results, satisfying the edge case.

---

### TC-61: Admin article list shows all articles with status indicators
**Acceptance Criterion**: AC-11.1
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. View the admin dashboard at `/admin`
3. Observe the article list table

**Expected Result**: All 17 seed articles (15 published + 2 drafts) are displayed in the list. Published articles show a green "已发布" badge. Draft articles show a gray/orange "草稿" badge. Each row shows title, category, status, publish date, and action buttons (edit, delete).
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-62: Admin article list sortable by publish date
**Acceptance Criterion**: AC-11.2
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Select "按日期排序" from the sort dropdown
3. Observe article ordering
4. Change sort to ascending

**Expected Result**: Articles reorder by publish date. Default is descending (newest first). Changing sort order reverses to ascending (oldest first). Results remain paginated correctly.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-63: Admin article list sortable by category
**Acceptance Criterion**: AC-11.3
**Priority**: High
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Select "按分类排序" from the sort dropdown
3. Observe article ordering

**Expected Result**: Articles are grouped and sorted alphabetically by category slug (jishu, pingce, xinche-fabu, xingye-xinwen). Within each category, default date ordering applies.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-64: Admin article list handles empty state
**Acceptance Criterion**: AC-11.4
**Priority**: High
**Type**: Functional

**Steps**:
1. Start with a clean database (delete all articles)
2. Log in to admin panel
3. View the admin dashboard

**Expected Result**: The page displays "暂无文章，点击"新建文章"开始创作" with a prominent "新建文章" button.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-65: Admin article list pagination with 100+ articles
**Acceptance Criterion**: AC-11 Edge Case (large list)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Create enough articles to exceed 10 per page (e.g., 25+ articles)
2. View admin dashboard
3. Observe pagination controls

**Expected Result**: The admin article list is paginated with 10 articles per page. Pagination controls appear with Previous/Next and page numbers.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

### TC-66: Admin filters by status (published only)
**Acceptance Criterion**: AC-11 Edge Case (status filter)
**Priority**: Medium
**Type**: Functional

**Steps**:
1. Log in to admin panel
2. Change the sort dropdown to filter by published status (or verify that drafts and published are both shown by default)
3. Observe the list

**Expected Result**: The admin list shows all articles by default (both published and drafts). If a status filter is available and applied, only articles matching that status appear.
**Actual Result**: Not Executed (manual E2E test requires running server)
**Status**: NOT_EXECUTED

---

## Won't Have Features (Reference Only)

The following acceptance criteria (AC-12 through AC-14) are not implemented in this release. Test cases are provided for documentation completeness but are marked as BLOCKED.

---

### TC-67: Reader registers a new account
**Acceptance Criterion**: AC-12.1
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-68: Registration fails with duplicate username
**Acceptance Criterion**: AC-12.2
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-69: Registration fails with weak password
**Acceptance Criterion**: AC-12.3
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-70: Authenticated reader posts a comment
**Acceptance Criterion**: AC-13.1
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-71: Empty comment submission is rejected
**Acceptance Criterion**: AC-13.2
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-72: Comments display in chronological order
**Acceptance Criterion**: AC-13.3
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-73: Share button opens WeChat share dialog
**Acceptance Criterion**: AC-14.1
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-74: Share button opens Weibo with pre-filled content
**Acceptance Criterion**: AC-14.2
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release

---

### TC-75: Share button copies article link to clipboard
**Acceptance Criterion**: AC-14.3
**Priority**: N/A
**Type**: Functional
**Status**: BLOCKED -- Feature not implemented in this release
