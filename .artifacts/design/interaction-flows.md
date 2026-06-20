# Interaction Flows

## Car News Vertical Website (汽车新闻垂类网站)

---

## Flow 1: Browse Home Page → Category → Read Article

**Primary Reader Journey (US-1, US-2)**

This is the most common user path: a reader arrives at the homepage, explores a category, selects an article, and reads it.

### Step 1: Home Page Arrival

- **Trigger**: User navigates to `/` (direct URL entry, search engine link, or social media referral).
- **Default State**: Home page renders with hero article (most recent published) and latest articles grid.
- **Loading State**: Skeleton placeholders (hero skeleton + 9 article card skeletons) shown during initial API fetch. Fetch completes within 2 seconds target.
- **Error State**: If articles API fails, full-page error banner with retry button replaces article content.
- **Empty State**: If no published articles exist, "暂无文章" message with construction notice.

### Step 2: Navigate to a Category

- **Trigger**: User clicks a category link in the header navigation (e.g., "新车发布").
- **Interaction**:
  1. Click event on nav link `public-header-nav-item-xinche-fabu`.
  2. Browser navigates to `/category/xinche-fabu` via client-side router (SPA pushState, no full page reload).
  3. PublicHeader state updates: "新车发布" link gets active styling (Primary Blue underline).
- **State Transition**: Home Page → Category Page.
  - Home page content unmounts from the DOM.
  - Category page mounts with loading state.
  - API request fires: `GET /api/articles?category=xinche-fabu&page=1`.
- **Loading State (Category Page)**: Category header title and description render immediately (static data). Article list area shows 6 skeleton ArticleCard placeholders. Filter bar inputs disabled.
- **Default State**: Article cards populate with fade-in animation (200ms). Pagination renders if >10 articles.
- **Error State**: If API fails, error banner with retry. Category header remains visible.
- **Empty State**: If category has no articles, "该分类下暂无文章" message.

### Step 3: Select and Read an Article

- **Trigger**: User clicks an article card's title link (or the hero "阅读全文" link).
- **Interaction**:
  1. Click event on `article-card-title` link or `hero-read-link`.
  2. Browser navigates to `/article/:id` via client-side router.
  3. The article `id` is extracted from the route parameter.
- **State Transition**: Category Page → Article Detail Page.
  - Category page content unmounts.
  - Article detail page mounts with loading state.
  - API request fires: `GET /api/articles/:id`.
- **Loading State**: Full-page skeleton: breadcrumb bar, title bar (80% width), two small meta bars, large cover image placeholder, multiple paragraph bars of varying widths.
- **Default State**: Article renders with breadcrumb, title, meta, cover image, rich text body. Page `<title>` updates to article title. Related articles load asynchronously (if applicable, US-10) and appear at bottom.
- **Error State**:
  - 404 (invalid ID): "文章未找到" with "返回首页" button.
  - Network/server error: "加载文章失败" with "重新加载" retry button.
- **Success Feedback**: Article fully rendered. Cover image lazy-loads with a fade-in once loaded (handled by `onload` event). If cover image fails to load, fallback silhouette image shown.
- **Undo/Redo**: Not applicable for navigation. Browser back button returns to previous page (category or search results) with preserved scroll position (if using scroll restoration).

---

## Flow 2: Search → Filter → Read Article

**Search Discovery Journey (US-4, US-6)**

A user searches for content about a specific topic, optionally filters results, and reads a matched article.

### Step 1: Initiate Search

- **Trigger**: User types a keyword into the search bar in the header and presses Enter or clicks the search icon.
- **Interaction**:
  1. User focuses `public-header-search-input` and types keyword (e.g., "宝马").
  2. User presses Enter key or clicks `public-header-search-submit`.
  3. Form submit event is intercepted by client-side handler (prevents full page refresh).
  4. Browser navigates to `/search?q=宝马` via router.
- **State Transition**: Current page → Search Results Page.
- **Input Validation**:
  - If search input is empty (only whitespace), submission is prevented. Input border flashes red briefly (300ms), no navigation occurs.
  - Search terms are trimmed of leading/trailing whitespace before query.

### Step 2: View Search Results

- **Default State**: Search header shows "搜索结果：宝马". Result count: "共找到 N 篇文章". Article cards display with keyword "宝马" highlighted in yellow in both titles and excerpts.
- **Loading State**: 6 skeleton article cards, search header already visible with query text. Filter bar inputs disabled.
- **Empty State**: "未找到与'宝马'相关的文章" with suggestions (check spelling, try shorter keywords, try different keywords, browse categories). Link to homepage for category browsing.
- **Error State**: Error banner "搜索请求失败，请稍后重试" with retry.

### Step 3: Apply Filters to Search Results

- **Trigger**: User selects additional filters (category checkboxes, date range).
- **Interaction**:
  1. User selects one or more categories from `filter-category-select` (e.g., checks "新车发布").
  2. User selects a date range: sets "开始日期" to "2026-01-01" and "结束日期" to "2026-06-20".
  3. On each filter change, a debounced API request fires (300ms debounce to avoid rapid-fire requests during multi-select).
  4. URL updates: `/search?q=宝马&category=xinche-fabu&dateFrom=2026-01-01&dateTo=2026-06-20&page=1`.
- **State Transition**: Search results reload with filters applied.
  - Loading: article list shows skeleton while filtered results load. Filter bar remains interactive but inputs disable during active request.
  - Success: filtered results render. Active filter chips appear below filter inputs:
    - Chip 1: "新车发布 ✕" (remove button)
    - Chip 2: "2026-01-01 至 2026-06-20 ✕" (remove button)
  - Result count updates to reflect filtered total.
  - Empty: if filters yield no results, same empty state as above.

### Step 4: Remove a Filter

- **Trigger**: User clicks the "✕" on an active filter chip.
- **Interaction**:
  1. Click on chip close button.
  2. The specific filter value is removed from the query state.
  3. The corresponding filter input resets (category unchecked, or date field cleared).
  4. New API request fires with remaining filters.
  5. URL updates.
- **Feedback**: Chip slides out (200ms), article list reloads.

### Step 5: Clear All Filters

- **Trigger**: User clicks "清除筛选" button.
- **Interaction**:
  1. All filter inputs reset to default (no category selected, date fields cleared).
  2. All filter chips removed.
  3. "清除筛选" button hides.
  4. API request fires with only the search keyword (`GET /api/articles/search?q=宝马&page=1`).
- **Feedback**: Article list reloads with full search results.

### Step 6: Read an Article from Search

- **Trigger**: User clicks an article card from search results.
- **Interaction**: Same as Flow 1, Step 3 (navigates to `/article/:id`).
- **Undo/Redo**: Browser back button returns to `/search?q=宝马&category=...&dateFrom=...&dateTo=...&page=N`, preserving search state and scroll position.

---

## Flow 3: Mobile Navigation (Hamburger Menu)

**Responsive Interaction (US-5)**

On viewports narrower than 768px, the primary navigation collapses into a hamburger menu.

### Open Menu

- **Trigger**: User taps `public-header-hamburger` icon button.
- **Interaction**:
  1. `click` or `touchend` event on hamburger button.
  2. `public-header-drawer-overlay` fades in (opacity 0→1, 300ms ease-out).
  3. `public-header-drawer` slides in from left edge (translateX: -100% → 0, 300ms ease-out).
  4. Focus moves to first focusable element inside drawer (close button).
  5. Hamburger button: `aria-expanded` set to `true`, `aria-label` changes to "关闭菜单".
  6. Body scroll locked (`overflow: hidden` on `<body>`).
- **Visual Feedback**: Hamburger icon animates to "X" close icon (three-bar to cross rotation, 200ms).

### Navigate Within Menu

- **Trigger**: User taps a category link inside the drawer (e.g., "评测").
- **Interaction**:
  1. Drawer closes (reverse animation, 200ms).
  2. Navigation to `/category/pingce` occurs.
  3. Overlay fades out.
  4. Body scroll unlocked.
  5. Hamburger icon reverts to three-bar.
  6. Focus returns to hamburger button.

### Search Within Menu

- **Trigger**: User taps into the search input inside the drawer, types a query, taps search button.
- **Interaction**:
  1. Drawer closes.
  2. Navigation to `/search?q=query`.
  3. Same drawer-close animation sequence.

### Close Menu Without Navigation

- **Trigger**: User taps the close "X" button inside the drawer, or taps the overlay backdrop.
- **Interaction**:
  1. Drawer slides out (translateX: 0 → -100%, 200ms ease-in).
  2. Overlay fades out (opacity 1→0, 200ms).
  3. Body scroll unlocked.
  4. Focus returns to hamburger button.
  5. `aria-expanded` set to `false`.

### Keyboard Interaction

- **Escape key**: When drawer is open, pressing Escape closes the drawer (same as close button).
- **Tab key**: Focus cycles through drawer elements. When focus reaches the last focusable element, Tab wraps back to close button (focus trap). Shift+Tab from first element wraps to last.

### Responsive Breakpoint Transition

- **Trigger**: User resizes browser window crossing the 768px threshold.
- **Interaction**:
  - If crossing from mobile (< 768px) to desktop (>= 768px): drawer closes automatically if open. Hamburger hides. Horizontal nav appears.
  - If crossing from desktop to mobile: hamburger appears, horizontal nav hides. Drawer starts closed.

---

## Flow 4: Admin Login → Dashboard → Create & Publish Article

**Admin Content Publishing Journey (US-3)**

An editor logs in, creates a new article, and publishes it to the site.

### Step 1: Access Admin Panel (Unauthenticated)

- **Trigger**: User navigates to any `/admin/*` route (e.g., `/admin`, `/admin/articles/new`) without a valid session.
- **Interaction**:
  1. Route guard checks authentication status (token presence and validity).
  2. If unauthenticated: redirect to `/admin/login?redirect=<original_url>`.
  3. Original intended URL preserved in `redirect` query parameter.
- **State Transition**: Any admin page → Login Page.

### Step 2: Log In

- **Trigger**: User enters credentials and clicks "登录" button.
- **Interaction**:
  1. Form submit event intercepted. Client-side validation: both fields must be non-empty.
  2. If validation passes: POST request to `POST /api/auth/login` with `{ username, password }`.
  3. **Loading State**: Button shows spinner + "登录中...", all inputs disabled.
  4. **Error State**:
     - Invalid credentials (401): Error message "用户名或密码错误，请重试". Fields cleared. Button re-enabled.
     - Rate limited (429): "登录尝试次数过多，请在 X 分钟后重试". Countdown timer shown. Button disabled until timer expires.
     - Network error (no response): "无法连接到服务器，请检查网络连接". Fields retained. Button re-enabled.
  5. **Success State**: Token received and stored. Redirect to `redirect` param URL or `/admin` if none.
- **Undo/Redo**: Not applicable for login action.
- **Accessibility**: Error message announced via `aria-live="assertive"` region.

### Step 3: View Article Dashboard

- **Trigger**: Redirect to `/admin` after successful login.
- **Default State**: Dashboard renders with article table. AdminHeader shows "欢迎，{username}". AdminSidebar highlights "文章管理".
- **Loading State**: Skeleton table rows (5 rows of pulsing bars). Action bar buttons visible.
- **Empty State**: No articles yet. "暂无文章" message with prominent "新建文章" button.
- **Error State**: If articles API fails, error banner with retry.

### Step 4: Navigate to Create Article

- **Trigger**: User clicks "新建文章" button in action bar (or sidebar link on desktop).
- **Interaction**: Navigation to `/admin/articles/new`. AdminSidebar highlights "新建文章".
- **State Transition**: Dashboard → Create Article Page.
  - Empty form renders immediately (no loading state needed — form is static).
  - Title input auto-focused.

### Step 5: Fill and Submit Article Form

- **Trigger**: User fills in all required fields and clicks "发布" (or "保存草稿").
- **Interaction**:
  1. User enters title in `form-field-title`.
  2. User selects category from `form-field-category` dropdown.
  3. User optionally enters cover image URL in `form-field-cover-image`. If provided, a live thumbnail preview appears below the input (small 120x80px image with `object-fit: cover`, updates on input blur).
  4. User optionally enters excerpt in `form-field-excerpt`, or leaves empty for auto-generation.
  5. User writes article body in rich text editor. Toolbar buttons (Bold, Italic, H2, H3, UL, OL, Blockquote, Link, Image) apply formatting. Editor supports keyboard shortcuts (Ctrl+B for bold, Ctrl+I for italic, etc.).
  6. User sets status toggle to "已发布" (for immediate publishing) or leaves at "草稿".
  7. Submit button text adapts: "发布" when status is 已发布, "保存草稿" when status is 草稿.
  8. User clicks submit button.

### Step 6: Form Validation (Client-Side)

- **Trigger**: Submit button click.
- **Validation Rules**:
  | Field | Rule | Error Message |
  |---|---|---|
  | Title | Required, max 200 chars | "请输入文章标题" / "标题不能超过200个字符" |
  | Category | Required (not placeholder) | "请选择文章分类" |
  | Body | Required, min 10 chars | "请输入正文内容" / "正文内容至少10个字符" |
  | Cover Image URL | If provided, must be valid URL starting with https:// | "请输入有效的URL地址，以https://开头" |
  | Excerpt | If provided, max 300 chars | "摘要不能超过300个字符" |
- **Error Feedback**:
  - Invalid field gets red border (2px solid Error Red).
  - Error message appears below the field in Error Red, Body S text.
  - Page scrolls to first invalid field (smooth scroll, `scrollIntoView({ behavior: 'smooth' })`).
  - Each error message has `role="alert"`.
- **If validation fails**: Submit blocked. Form remains editable. User corrects and re-submits.
- **If validation passes**: Proceed to API submission.

### Step 7: API Submission

- **Trigger**: Client-side validation passed.
- **Request**: `POST /api/articles` with article data.
- **Loading State**: Submit button disabled + spinner + "发布中..." or "保存中...". All form inputs disabled. Cancel button disabled.
- **Error State (Server)**:
  - 400 (bad request): "请求数据有误，请检查后重试". Form re-enabled with data retained.
  - 500 (server error): "服务器错误，请稍后重试". Form re-enabled with data retained.
  - Network error: "网络连接失败，请检查网络后重试". Form re-enabled with data retained.
  - Error banner appears at top of form, auto-scrolled into view.
- **Success State**:
  - Brief visual confirmation: green checkmark overlay animation on the form (500ms).
  - Redirect to `/admin` after 800ms.
  - On the dashboard, the new article appears at the top of the table (sorted by date descending, newest first).
  - Success toast: "文章已成功发布" or "草稿已保存" depending on status.
- **Undo/Redo**: Direct undo not supported. If user accidentally publishes, they must navigate to edit the article and change status to 草稿. If user forgets to publish a draft, they can edit and change status to 已发布.

### Step 8: Verify Publication (Optional)

- **Trigger**: Editor wants to verify the article appears on the public site.
- **Interaction**:
  1. Click "返回前台" in AdminHeader.
  2. Navigate to the appropriate category page.
  3. Verify new article appears in the list.
  4. Click article to verify rendering.
- **Feedback**: Article visible to readers immediately upon publish.

---

## Flow 5: Admin Edit Existing Article

**Content Update Journey (US-7)**

An editor edits an existing article's content, category, or publication status.

### Step 1: Navigate to Edit

- **Trigger**: User clicks "编辑" button on an article row in the Dashboard table.
- **Interaction**: Navigation to `/admin/articles/:id/edit`.
- **State Transition**: Dashboard → Edit Article Page.
  - Loading state: full-page centered spinner with "加载文章数据..." text.
  - API request: `GET /api/articles/:id`.
- **Loading State**: Spinner visible until article data loads.
- **Error State (Load)**:
  - 404: "文章未找到" with "返回文章列表" button.
  - Server error: "加载文章数据失败" with retry button.
- **Default State**: Form pre-populated with article data. Page header shows "编辑文章" + article title sub-header.

### Step 2: Modify Article Fields

- **Trigger**: User edits any form field (title, category, cover URL, excerpt, body, status).
- **Interaction**:
  1. User modifies fields as needed. All fields behave identically to Create Article form.
  2. Status toggle: if user changes from 已发布 to 草稿, the article will be unpublished (removed from public site). A subtle warning text appears: "切换为草稿后，文章将不再对读者可见" (Body S, Warning Orange).
  3. Cover image URL: if changed, thumbnail preview updates on blur.

### Step 3: Save Changes

- **Trigger**: User clicks "保存" button.
- **Interaction**:
  1. Client-side validation (same rules as Create, Flow 4 Step 6).
  2. **API Request**: `PUT /api/articles/:id` with updated article data.
  3. **Loading State**: Save button shows spinner + "保存中...", all fields disabled.
  4. **Error State**: "保存失败：[error message]" banner. Fields re-enabled with data retained.
  5. **Success State**: Brief checkmark animation, redirect to `/admin` with toast "文章已成功更新".
- **Undo/Redo**: No direct undo. User can re-edit and revert changes manually. Browser form state is not preserved across navigation (SPA behavior).

### Step 4: Cancel Without Saving

- **Trigger**: User clicks "取消" button.
- **Interaction**:
  1. If any field has been modified (dirty form state), a confirmation dialog appears:
     - "您有未保存的更改" (title)
     - "确定要放弃更改并返回文章列表吗？" (body)
     - Buttons: "继续编辑" (primary) and "放弃更改" (secondary/danger).
  2. If no changes detected, immediate navigation to `/admin`.
- **State Transition**: If confirmed, Edit Page → Dashboard.

---

## Flow 6: Admin Delete Article

**Content Removal Journey (US-9)**

An editor permanently removes an article, with confirmation to prevent accidents.

### Step 1: Initiate Delete

- **Trigger**: User clicks "删除" button on an article row in the Dashboard table, or "删除文章" button on the Edit Article page.
- **Interaction**:
  1. `delete-confirm-dialog` overlay fades in (opacity 0→1, 200ms).
  2. `delete-confirm-dialog` card scales in (scale 0.9→1, opacity 0→1, 200ms).
  3. Body scroll locked.
  4. Focus trapped inside dialog (first focusable: "取消" button).
  5. Dialog message includes the article title: "确定要删除文章"[标题]"吗？此操作不可撤销。"

### Step 2: Confirm or Cancel

**Path A: Confirm Delete**

- **Trigger**: User clicks "确认删除" button.
- **Interaction**:
  1. **Loading State**:
     - Confirm button shows spinner + "删除中...", turns fully Error Red with white text.
     - Cancel button disabled.
     - Dialog remains visible but inputs disabled.
  2. **API Request**: `DELETE /api/articles/:id`.
  3. **Error State**:
     - Dialog shows error message below the warning text: "删除失败，请稍后重试" (Error Red).
     - Confirm button re-enabled (text reverts to "确认删除").
     - Cancel button re-enabled.
     - User can retry or cancel and close dialog.
  4. **Success State**:
     - Dialog closes (fade-out + scale-down, 150ms).
     - Body scroll unlocked.
     - If on Dashboard: article row slides out of table (height collapses to 0 over 300ms ease-out, then row removed from DOM).
     - If on Edit page: redirect to `/admin` (no animation of the current page).
     - Success toast appears: "文章已成功删除" (green, auto-dismiss 3s).
     - If table becomes empty after deletion, dashboard transitions to Empty state.

**Path B: Cancel Delete**

- **Trigger**: User clicks "取消" button, or presses Escape key, or clicks overlay backdrop.
- **Interaction**:
  1. Dialog closes (scale-down + fade-out, 150ms).
  2. Body scroll unlocked.
  3. Focus returns to the "删除" button that triggered the dialog.
- **No API request made**. No state change.

### Undo Consideration

- Delete is permanent with no undo mechanism in MVP (out of scope: version history, soft delete).
- The confirmation dialog serves as the primary safety net.
- If a user accidentally deletes an article, they must recreate it manually.

---

## Flow 7: Pagination Navigation

**List Navigation Journey (US-8)**

A user navigates through multi-page article listings.

### Step 1: Navigate to a Page

- **Trigger**: User clicks a page number button, "上一页", or "下一页" in the Pagination component.
- **Interaction**:
  1. Click event on pagination button.
  2. Current page determined from button (direct page number, or current +/- 1 for prev/next).
  3. URL updated with `?page=N` query parameter (via router, no full reload).
  4. API request fires with new page number: `GET /api/articles?page=N&...(other filters)`.
  5. **Loading State**:
     - Article list area shows skeleton ArticleCard placeholders (number matching current items per page, max 10).
     - Pagination buttons remain visible but all become `aria-disabled="true"` and non-interactive during load.
     - Active/current page button keeps its highlight but gets a subtle pulse animation to indicate transition.
  6. **Default State**:
     - New articles render with fade-in (200ms).
     - Pagination updates: new current page highlighted, prev/next buttons update disabled state.
     - Scroll position: smooth-scroll to top of article list (`article-list-section.scrollIntoView({ behavior: 'smooth' })`).
  7. **Error State**:
     - If page fetch fails, pagination remains at previous page.
     - Error toast/banner: "加载页面失败，请重试".
     - Pagination buttons re-enabled.
  8. **Empty State**:
     - Only possible if a page number exceeds total pages (e.g., URL manipulation). Redirect to page 1 of current view.

### Keyboard Navigation for Pagination

- Tab to pagination buttons. Enter or Space to activate.
- When on first page, "上一页" is `aria-disabled="true"` and removed from tab order (`tabindex="-1"`).
- When on last page, "下一页" is similarly disabled.
- Current page button: `aria-current="page"`.

### Mobile Pagination

- Only "上一页" and "下一页" buttons visible with page indicator "第 X/共 N 页".
- Swipe gesture (stretch goal, not MVP): user swipes left/right on article list to change pages (like a carousel). Not implemented in MVP.

---

## Flow 8: Error Recovery (Network Failure & Retry)

**Global Error Handling Pattern**

This flow describes the consistent error-recovery interaction across all pages.

### Step 1: Error Encountered

- **Trigger**: An API request fails (network timeout, server 500, or no internet connection).
- **Detection**: The API client layer (axios/fetch wrapper) catches the error and categorizes it:
  - `NetworkError`: No response received (timeout, no internet, DNS failure).
  - `ServerError`: Response with 5xx status.
  - `ClientError`: Response with 4xx status (not a "recoverable" error in the same way — handled contextually).

### Step 2: Error State Rendered

- **Interaction**: The page component transitions from Loading or Default to Error state.
- **Visual**:
  - Article list (or affected content area) replaced by centered error banner.
  - Error icon (circle-exclamation, 48x48px, Error Red).
  - Error title (Heading M, Text Primary): Context-appropriate message.
  - Error sub-text (Body M, Text Secondary): Context-appropriate guidance.
  - **Retry button**: "重新加载" (Primary Blue, white text, min 44x44px touch target).
- **What remains visible**: Static page elements (header, footer, sidebar, breadcrumbs, page title where available).

### Step 3: Retry

- **Trigger**: User clicks "重新加载" button.
- **Interaction**:
  1. Error state returns to Loading state (skeleton placeholders).
  2. Original API request re-fires with same parameters.
  3. **Success**: Page transitions to Default state with fetched data.
  4. **Repeat Failure**: Page returns to Error state. Optionally, a different message: "重试失败，请检查网络连接或稍后再试" (to communicate that this is a second attempt).
- **No limit on retries**: User can retry indefinitely. No exponential backoff visible to user (API client may implement internally).

### Step 4: Manual Page Refresh (Alternative)

- **Trigger**: User refreshes the browser (F5 / Cmd+R) or re-enters the URL.
- **Interaction**: Full page reload. The SPA bootstraps and follows normal loading → default/error flow.
- **Behavior**: Essentially a clean retry from scratch.

### Persistent Offline Detection

- If the browser reports `navigator.onLine === false`:
  - A persistent banner appears at the top of the page (below header): "当前处于离线状态，部分功能不可用" with Warning Orange background.
  - Banner dismisses automatically when `online` event fires (browser comes back online).
  - While offline: all API-dependent content shows Error state. Static pages (login form, etc.) remain partially usable.

---

## Flow 9: Direct URL Access & Deep Linking

**Casual Visitor Journey (Persona 3)**

A user arrives via a shared URL or search engine result.

### Article Deep Link

- **Trigger**: User opens `/article/123` directly (from WeChat share, Google search result, etc.).
- **Interaction**:
  1. SPA router matches the route.
  2. Article Detail Page loads with loading state (full-page skeleton).
  3. API request: `GET /api/articles/123`.
  4. **404 Scenario**: Article ID does not exist or article is draft (not published). User sees "文章未找到" error state with "返回首页" link. No redirect to login (public page, not admin).
  5. **Success Scenario**: Article renders normally. User can then navigate to category or home via breadcrumbs/nav.

### Category Deep Link

- **Trigger**: User opens `/category/xinche-fabu` directly.
- **Interaction**:
  1. Category Page loads with loading state.
  2. API request: `GET /api/articles?category=xinche-fabu&page=1`.
  3. Standard Category Page flow (Flow 1, Step 2).

### Search Deep Link

- **Trigger**: User opens `/search?q=宝马` directly.
- **Interaction**:
  1. Search Results Page loads with loading state.
  2. Search bar in header pre-populated with "宝马" (query param read from URL on mount).
  3. API request: `GET /api/articles/search?q=宝马&page=1`.
  4. Standard Search Results flow (Flow 2).

### Admin Deep Link (Unauthenticated)

- **Trigger**: User opens `/admin/articles/new` directly without a session.
- **Interaction**:
  1. Route guard detects no valid token.
  2. Redirect to `/admin/login?redirect=/admin/articles/new`.
  3. After successful login, redirect back to `/admin/articles/new`.
  4. Create Article page renders normally.

---

## Flow 10: Browser Navigation (Back / Forward)

**SPA History Management**

### Back Button Behavior

- **Trigger**: User presses browser Back button.
- **Interaction**:
  1. SPA router detects `popstate` event.
  2. Previous route re-activated.
  3. **Scroll restoration**: If the browser supports `history.scrollRestoration = 'auto'`, scroll position restored. Otherwise, page scrolls to top.
  4. **Data caching**: Previously fetched data may be served from an in-memory cache (React state, context, or a lightweight client-side cache) to avoid re-fetching. Cache TTL: 5 minutes for article lists, 10 minutes for article detail. Cache invalidated on mutations (create/edit/delete).
  5. **No loading state** if data is cached and fresh. If cache expired or missing, loading state shown while re-fetching.

### Forward Button Behavior

- **Trigger**: User presses browser Forward button after having gone Back.
- **Interaction**:
  1. Same `popstate` handling.
  2. Forward navigation restores the page state that was present before Back was pressed.
  3. Data cache may still be warm, avoiding re-fetch.

### Form State Warning (Edit Article Only)

- **Trigger**: User presses Back while editing an article with unsaved changes.
- **Interaction**:
  1. Before navigation, check if form is dirty (any field differs from original data).
  2. If dirty: show browser-native `beforeunload` dialog or a custom confirmation dialog (SPA navigation intercept).
  3. If clean: navigate immediately.
- This applies only to Edit Article. Create Article does not warn (fields are empty by default).

---

## Summary of All State Transitions

```
                    +-----------+
                    |  Any URL  |
                    +-----+-----+
                          |
          +---------------+---------------+
          |                               |
     Public Site                      Admin Panel
          |                               |
  +-------+-------+              +--------+--------+
  |               |              |                 |
  Home          Login         Dashboard        Article
  |               |              |               Editor
  v               v              v                 |
Category  -->  Search        Create/Edit      +---+---+
  |               |              |            |       |
  v               v              v         Create    Edit
Article         Article        (Publish)
  Detail          Detail
```

**Primary Transitions**:
- Home <-> Category (via nav links)
- Home <-> Article Detail (via article cards / breadcrumb)
- Category <-> Article Detail (via article cards / breadcrumb)
- Search <-> Article Detail (via article cards / breadcrumb)
- Category <-> Search (via header search bar)
- Any public page -> Admin Login (via direct URL only, no public link)
- Admin Login -> Dashboard (on successful auth)
- Dashboard <-> Create Article (via sidebar / cancel button)
- Dashboard <-> Edit Article (via edit button / cancel or save)
- Admin pages -> Public pages (via "返回前台" link)
