# Frontend Test Plan

## Car News Vertical Website (汽车新闻垂类网站)

---

## Test Strategy

### Testing Pyramid

```
     /\
    / E2E \          (Future: Playwright / Cypress)
   /------\
  /  Int.  \         (Component integration tests)
 /----------\
/   Unit     \       (Utilities, hooks, contexts, API service)
/-------------\
```

### Tools

- **Test Runner**: Vitest (fast, Vite-native, Jest-compatible)
- **Component Testing**: @testing-library/react + @testing-library/user-event
- **Assertions**: @testing-library/jest-dom
- **Environment**: jsdom

---

## Coverage Targets

| Category | Coverage Target | Priority |
|----------|----------------|----------|
| Utility functions | 100% | High |
| Custom hooks | 90%+ | High |
| Context providers | 85%+ | High |
| API service layer | 80%+ | Medium |
| Shared components | 85%+ | High |
| Page components | 60%+ | Medium |
| Form validation | 100% | High |

---

## Test Suites

### 1. Utility Functions (`src/tests/utils.test.js`)

**Coverage**:
- `formatDate.js`: formatDateChinese, formatDateInput, formatRelativeTime
- `categoryMap.js`: getCategoryBySlug, getCategoryName, getCategoryDescription, isValidCategorySlug
- `highlightText.js`: highlightText with various inputs
- `validation.js`: validateArticleForm with all validation rules

**Test Cases** (28 total):
- Date formatting: valid dates, empty/null/undefined inputs, invalid dates, relative times
- Category mapping: valid slugs, invalid slugs, null handling, list count
- Text highlighting: matching keyword, empty keyword, empty text, case insensitivity
- Form validation: empty title/category/body, too-short body, invalid URL protocol, non-URL string, valid submission, optional fields

### 2. Shared Components (`src/tests/components.test.jsx`)

**Breadcrumb (4 tests)**:
- Renders items with correct labels
- Empty items renders nothing
- Last item has aria-current="page"
- Navigation has accessible aria-label

**Pagination (7 tests)**:
- Hides when totalPages is 1
- Renders prev/next buttons for multiple pages
- Disables prev on first page
- Disables next on last page
- Calls onPageChange with correct page number
- Marks current page with aria-current="page"
- Navigation has accessible aria-label

**ErrorBanner (5 tests)**:
- Renders title and subtitle
- Shows retry button when onRetry callback provided
- onClick calls onRetry
- Hides retry button when no onRetry
- Has role="alert" for accessibility

**EmptyState (4 tests)**:
- Renders title
- Renders subtitle when provided
- Renders suggestions list when provided
- Renders action button as link when actionTo provided

**ArticleCard (5 tests)**:
- Renders article title and category badge
- Root element is `<article>` (semantic HTML)
- Title links to correct article detail URL
- Shows fallback when no cover image
- Returns null when article is null/undefined

**DeleteConfirmDialog (6 tests)**:
- Renders when isOpen is true
- Does not render when isOpen is false
- Calls onCancel when cancel button clicked
- Calls onConfirm when confirm button clicked
- Shows loading state with disabled buttons
- Shows error message when error prop set
- Has role="dialog" for accessibility

### 3. Context Providers (`src/tests/contexts.test.jsx`)

**ToastContext (2 tests)**:
- Provides success() and error() functions
- Throws error when useToast used outside provider

**AuthContext (3 tests)**:
- Initial state is unauthenticated
- logout() clears user state
- Throws error when useAuth used outside provider

### 4. Custom Hooks (`src/tests/hooks.test.js`)

**useDebounce (2 tests)**:
- Returns initial value immediately
- Debounces value changes by specified delay

**useOnlineStatus (1 test)**:
- Returns navigator.onLine value

### 5. API Service (`src/tests/api.test.js`)

**ApiError (1 test)**:
- Constructor sets code, message, status, details correctly

**Token Management (3 tests)**:
- storeAuth sets localStorage items
- clearAuth removes localStorage items
- isAuthenticated returns correct boolean based on token presence

---

## Critical User Paths (Manual / Integration Testing)

These flows should be tested manually or via E2E tests in a later phase:

### Flow 1: Browse Home -> Category -> Read Article
1. Navigate to `/`
2. Verify hero article displays with cover image, title, date, excerpt
3. Verify 9 article cards in grid below hero
4. Click category "新车发布" in nav
5. Verify breadcrumb shows "首页 > 新车发布"
6. Verify category description displays
7. Click an article card title
8. Verify article detail renders with breadcrumb, title, meta, cover image, body
9. Verify related articles section at bottom
10. Click browser Back button
11. Verify return to category page with scroll position

### Flow 2: Search -> Filter -> Read Article
1. Type "宝马" in search bar, press Enter
2. Verify URL updates to `/search?q=宝马`
3. Verify search header shows "搜索结果：宝马"
4. Verify result count updates
5. Select category filter "新车发布"
6. Verify URL includes `category=xinche-fabu`
7. Verify filter chip appears
8. Select date range filter
9. Verify chips update
10. Click a result article
11. Verify article detail page

### Flow 3: Mobile Navigation
1. Resize to 375px width
2. Verify hamburger icon visible, nav links hidden
3. Click hamburger
4. Verify drawer slides from left, overlay visible
5. Verify category links in drawer
6. Verify search in drawer
7. Click a category link
8. Verify drawer closes, navigation occurs
9. Click hamburger again
10. Press Escape key
11. Verify drawer closes

### Flow 4: Admin Login -> Dashboard -> Create/Publish
1. Navigate to `/admin` without auth
2. Verify redirect to `/admin/login?redirect=%2Fadmin`
3. Enter credentials, click 登录
4. Verify redirect to `/admin`
5. Verify dashboard renders with article table (or empty state)
6. Click "新建文章"
7. Verify empty form with title input focused
8. Fill all required fields
9. Toggle status to "已发布"
10. Click "发布"
11. Verify redirect to dashboard with toast "文章已成功发布"
12. Verify new article appears in table

### Flow 5: Edit Article
1. On dashboard, click "编辑" on an article
2. Verify form pre-populated with article data
3. Modify title
4. Click "保存"
5. Verify toast "文章已成功更新"
6. Verify dashboard reflects changes

### Flow 6: Delete Article
1. On dashboard, click "删除" on an article
2. Verify delete dialog with article title
3. Click "确认删除"
4. Verify loading state on button
5. Verify article removed from table
6. Verify toast "文章已成功删除"
7. Test cancel: click "取消" -> verify dialog closes, article remains

---

## Edge Cases to Test

### Error Handling
- [ ] Network failure during article list fetch -> error banner with retry
- [ ] 404 article ID -> "文章未找到" error
- [ ] Invalid category slug -> "分类不存在" error
- [ ] Login with wrong credentials -> error message, fields cleared
- [ ] Login network error -> "无法连接到服务器"
- [ ] Rate limit (429) -> countdown timer shown
- [ ] Form submission server error -> error banner, fields re-enabled
- [ ] Delete failure -> error in dialog, can retry
- [ ] Image load failure -> fallback SVG displayed

### Empty States
- [ ] No published articles on home -> "暂无文章" with construction notice
- [ ] Category with no articles -> "该分类下暂无文章"
- [ ] Search with no results -> suggestions list, "浏览全部分类" button
- [ ] Admin dashboard empty -> "暂无文章" with "新建文章" button

### Loading States
- [ ] Home page initial load -> skeleton hero + 9 skeleton cards
- [ ] Category page load -> skeleton cards, header visible
- [ ] Search loading -> skeleton cards, search header visible
- [ ] Article detail loading -> full-page article skeleton
- [ ] Dashboard loading -> skeleton table rows
- [ ] Edit article loading -> full-page spinner "加载文章数据..."
- [ ] Login submitting -> spinner + "登录中...", inputs disabled
- [ ] Form submitting -> spinner + disabled fields

### Responsive
- [ ] Mobile (<768px): hamburger menu, single-column cards, simplified pagination
- [ ] Tablet (768-1023px): 2-column grid, narrow sidebar
- [ ] Desktop (1024px+): 3-column grid, full sidebar
- [ ] Window resize crossing breakpoints -> nav mode switches correctly

### Accessibility
- [ ] All interactive elements keyboard accessible (Tab / Enter / Space / Escape)
- [ ] Focus rings visible on all interactive elements
- [ ] Modals/drawers trap focus and restore on close
- [ ] Screen reader announces dynamic content (aria-live regions)
- [ ] Form errors linked to inputs via aria-describedby
- [ ] All images have alt text
- [ ] Touch targets minimum 44x44px

---

## Running Tests

```bash
cd src/frontend

# Install dependencies
npm install

# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npx vitest --coverage

# Run specific test file
npx vitest src/tests/utils.test.js
```

---

## Known Limitations (MVP)

1. **No E2E tests**: Manual testing required for full user flows. E2E can be added with Playwright in a follow-up phase.
2. **No image upload**: Cover images require external HTTPS URLs; no file upload endpoint in API.
3. **Rich text editor**: Uses contentEditable with execCommand (simple); may need replacement with a more robust editor (TipTap, Slate) for production.
4. **No i18n framework**: Text is hardcoded in Chinese; no locale switching.
5. **Cache strategy**: No formal client-side cache; data is re-fetched on every navigation. Lightweight in-memory caching can be added with React Query in future iteration.
6. **Scroll restoration**: Relies on browser default behavior; may vary across browsers.
