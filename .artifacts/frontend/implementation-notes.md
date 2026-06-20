# Frontend Implementation Notes

## Car News Vertical Website (汽车新闻垂类网站)

---

## Architecture Overview

### Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| UI Framework | React | 18.3.x |
| Routing | React Router DOM | 6.23.x |
| Build Tool | Vite | 5.3.x |
| CSS | CSS Modules with BEM naming | — |
| Testing | Vitest + Testing Library | 1.6.x |
| HTTP Client | Native fetch (wrapper) | — |

### Project Structure

```
src/frontend/
├── index.html                          # Entry HTML
├── package.json                        # Dependencies and scripts
├── vite.config.js                      # Vite configuration with proxy
├── public/
│   └── favicon.svg                     # Site favicon
└── src/
    ├── main.jsx                        # React DOM entry point
    ├── App.jsx                         # Root component with router
    ├── index.css                       # Design tokens and global styles
    ├── services/
    │   └── api.js                      # Typed API client (all endpoints)
    ├── contexts/
    │   ├── AuthContext.jsx              # Authentication state management
    │   └── ToastContext.jsx             # Global toast notifications
    ├── hooks/
    │   ├── useDebounce.js              # Debounce hook for search/filter
    │   ├── useAsyncData.js             # Generic async data fetching
    │   └── useOnlineStatus.js          # Browser online/offline detection
    ├── utils/
    │   ├── categoryMap.js              # Category slug-to-name mapping
    │   ├── formatDate.js               # Chinese date formatting
    │   ├── highlightText.js            # Search keyword highlighting
    │   └── validation.js               # Article form validation rules
    ├── admin/
    │   ├── AdminLayout.jsx             # Protected admin route wrapper
    │   └── AdminLayout.module.css
    ├── components/                     # Shared components
    │   ├── PublicHeader/               # Sticky top nav (desktop + mobile)
    │   ├── PublicFooter/               # Site footer
    │   ├── ArticleCard/                # Article summary card
    │   ├── Pagination/                 # Page navigation
    │   ├── Breadcrumb/                 # Breadcrumb trail
    │   ├── AdminHeader/                # Admin top bar
    │   ├── AdminSidebar/               # Admin side navigation
    │   ├── DeleteConfirmDialog/        # Modal delete confirmation
    │   ├── Toast/                      # Toast notification container
    │   ├── ErrorBanner/                # Reusable error display with retry
    │   ├── EmptyState/                 # Reusable empty state display
    │   ├── LoadingSkeleton/            # Skeleton loaders (article, hero, table, page)
    │   └── RichTextEditor/             # ContentEditable WYSIWYG editor
    ├── pages/                          # Page components
    │   ├── Home/                       # `/` - Hero + latest articles grid
    │   ├── Category/                   # `/category/:slug` - Filtered articles
    │   ├── SearchResults/              # `/search?q=...` - Search with filters
    │   ├── ArticleDetail/              # `/article/:id` - Full article view
    │   ├── AdminLogin/                 # `/admin/login` - Login form
    │   ├── AdminDashboard/             # `/admin` - Article management table
    │   ├── CreateArticle/              # `/admin/articles/new` - Article editor
    │   └── EditArticle/                # `/admin/articles/:id/edit` - Article editor
    └── tests/
        ├── setup.js                    # Test environment setup
        ├── utils.test.js               # Utility function tests
        ├── components.test.jsx          # Shared component tests
        ├── contexts.test.jsx            # Context provider tests
        ├── api.test.js                 # API service layer tests
        └── hooks.test.js               # Custom hook tests
```

---

## Design Decisions

### 1. State Management: React Context + Local State

**Decision**: Use React Context for cross-cutting concerns (Auth, Toast) and local `useState`/`useEffect` for page-level state.

**Rationale**:
- No external state library needed for this scale (8 pages, limited shared state).
- Auth state is the only truly global state — handled by `AuthContext`.
- Toast notifications are global UI state — handled by `ToastContext`.
- Article data, form state, and UI states are page-local, using React's native hooks.

### 2. CSS Modules with BEM Naming

**Decision**: CSS Modules with BEM (Block Element Modifier) naming convention.

**Rationale**:
- Scoped styles without runtime overhead — Vite handles CSS Modules natively.
- BEM naming matches the design spec's CSS naming convention.
- No CSS-in-JS library needed — keeps bundle size small.
- Global design tokens defined as CSS custom properties in `index.css`.

### 3. Native Fetch + Custom Wrapper

**Decision**: Native `fetch` API with a thin wrapper instead of Axios.

**Rationale**:
- Zero additional dependencies.
- The wrapper (`services/api.js`) provides typed functions for each API endpoint.
- Custom `ApiError` class captures error code, message, status, and field-level details.
- Token management (store, clear, isAuthenticated) co-located with the API service.

### 4. Route Structure

**Decision**: Flat route structure with layout composition.

**Rationale**:
- Public pages render independently (PublicHeader/PublicFooter included in each page).
- Admin pages use `AdminLayout` as an outlet wrapper with `AdminHeader` and `AdminSidebar`.
- Login page is isolated (no admin layout, no public header).
- Route guard in `AdminLayout` redirects unauthenticated users to `/admin/login?redirect=...`.

### 5. Protected Route Pattern

**Decision**: Render-time check in `AdminLayout` using `useAuth()`.

**Behavior**:
1. While auth state is loading (token verification), show full-page spinner.
2. If unauthenticated, render `<Navigate>` to login with redirect param.
3. If authenticated, render `<Outlet>` for child routes.
4. This prevents flash of admin UI before auth check completes.

### 6. 5 UI States Per Screen

Every page implements all 5 required states:

| State | Implementation Pattern |
|-------|----------------------|
| **Default** | Full rendered page with data |
| **Loading** | Skeleton placeholders (shimmer animation) for content areas; static elements (header, nav) visible |
| **Error** | ErrorBanner component with retry button; static elements remain |
| **Empty** | EmptyState component with contextual icon, message, and action |
| **Success** | Fade-in animation (200ms opacity) on content; toast notification for mutations |

### 7. Responsive Strategy

**5 breakpoints with mobile-first approach**:

| Breakpoint | Width | Behavior |
|------------|-------|----------|
| Small Mobile | 320-479px | Single column, full-width cards, mobile-optimized inputs |
| Mobile | 480-767px | Single column, hamburger menu, simplified pagination, bottom tab bar in admin |
| Tablet | 768-1023px | 2-column grid, horizontal nav, narrow sidebar (icons only) |
| Desktop | 1024-1439px | 3-column grid, full nav, full sidebar (220px) |
| Large Desktop | 1440px+ | Max-width container (1200px) centered |

Mobile-specific behaviors:
- PublicHeader: hamburger menu with slide-out drawer (300px, 80vw max)
- Pagination: simplified to prev/next with "第X/共N页" indicator
- AdminSidebar: hidden on mobile, replaced by bottom tab bar
- Dashboard table: switches to card layout on mobile
- Forms: full-width, vertically stacked fields

### 8. Accessibility (WCAG 2.1 AA)

All pages follow accessibility best practices:

- **Semantic HTML**: `<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`, `<aside>`, `<time>`, `<figure>`
- **ARIA labels**: All interactive elements have descriptive `aria-label` attributes
- **Focus management**: Visible focus ring (3px solid Primary Blue), focus trapping in modals/drawers
- **Keyboard navigation**: All interactive elements keyboard-accessible, Escape to close modals/drawers
- **Screen reader**: `aria-live` regions for dynamic updates, `role="alert"` for errors, `sr-only` class for hidden labels
- **Touch targets**: Minimum 44x44px (WCAG 2.1 AA), 8px spacing between targets
- **Color contrast**: All text meets 4.5:1 minimum contrast ratio against background
- **Forms**: Associated `<label>` elements, `aria-required`, `aria-invalid`, `aria-describedby` for errors

### 9. Performance Optimizations

- Lazy-loaded images with `loading="lazy"` attribute
- Fade-in transitions for images on load (opacity 0 -> 1)
- Skeleton screens instead of spinners for content loading
- CSS Modules for scoped, dead-code-eliminatable styles
- No runtime CSS-in-JS overhead

---

## Component Tree

```
App
├── PublicHeader (all public pages)
│   ├── Logo (Link to /)
│   ├── Nav (4 category links)
│   ├── SearchForm (desktop)
│   ├── HamburgerButton (mobile)
│   └── Drawer (mobile nav + search)
├── PublicFooter (all public pages)
├── ToastContainer (global, fixed position)
├── Routes
│   ├── Home
│   │   ├── Hero (featured article)
│   │   ├── ArticleCard[] (grid)
│   │   └── Pagination
│   ├── CategoryPage
│   │   ├── Breadcrumb
│   │   ├── FilterBar (date inputs, filter chips)
│   │   ├── ArticleCard[]
│   │   └── Pagination
│   ├── SearchResults
│   │   ├── Breadcrumb
│   │   ├── FilterBar (category checkboxes, date inputs, chips)
│   │   ├── ArticleCard[] (with highlighted keywords)
│   │   └── Pagination
│   ├── ArticleDetailPage
│   │   ├── Breadcrumb
│   │   ├── Article (rich text body)
│   │   └── RelatedArticles (ArticleCard[])
│   ├── AdminLogin (isolated, no layout)
│   │   └── LoginForm
│   └── AdminLayout (protected wrapper)
│       ├── AdminHeader
│       ├── AdminSidebar
│       └── Outlet
│           ├── AdminDashboard
│           │   ├── ActionBar (sort, create button)
│           │   ├── Table (desktop) / Cards (mobile)
│           │   ├── Pagination
│           │   └── DeleteConfirmDialog
│           ├── CreateArticle
│           │   ├── Form (title, category, cover, excerpt)
│           │   ├── RichTextEditor
│           │   └── StatusToggle
│           └── EditArticle
│               ├── Form (pre-populated)
│               ├── RichTextEditor
│               ├── StatusToggle
│               └── DeleteConfirmDialog
```

---

## State Management Approach

### Auth Flow

```
User navigates to /admin/*
  -> AdminLayout mounts
  -> AuthContext checks localStorage token
  -> If token exists: GET /api/auth/me to verify
     -> Valid: render admin content
     -> Invalid: clear token, redirect to login
  -> If no token: redirect to /admin/login?redirect=...

User submits login form
  -> POST /api/auth/login { username, password }
  -> Success: store token + username in localStorage, redirect
  -> Error 401: show "用户名或密码错误"
  -> Error 429: show rate limit message with retry timer
  -> Network error: show "无法连接到服务器"

User logs out
  -> Clear token from localStorage
  -> Set user state to null
  -> Navigate to /admin/login
```

### Toast Notification Flow

```
Mutation succeeds (create/edit/delete)
  -> toast.success("message") called
  -> Toast added to context state
  -> Rendered in ToastContainer (top-right)
  -> Auto-dismisses after 3 seconds
  -> Can be manually dismissed with X button

Mutation fails
  -> toast.error("message") called
  -> Toast displayed with red left border
```

### Data Fetching Pattern

Each page follows the same pattern:
1. `useState` for data, pagination, loading, error
2. `useCallback` fetch function with dependencies
3. `useEffect` triggers fetch on mount and dep changes
4. Conditional rendering for 5 states
5. Retry calls the same fetch function
6. Pagination updates URL params -> triggers re-fetch

---

## Routing Setup

### Route Definitions

| Path | Component | Auth Required | Layout |
|------|-----------|---------------|--------|
| `/` | Home | No | PublicHeader + PublicFooter |
| `/category/:slug` | CategoryPage | No | PublicHeader + PublicFooter |
| `/search` | SearchResults | No | PublicHeader + PublicFooter |
| `/article/:id` | ArticleDetailPage | No | PublicHeader + PublicFooter |
| `/admin/login` | AdminLogin | No (isolated) | None |
| `/admin` | AdminDashboard | Yes | AdminLayout |
| `/admin/articles/new` | CreateArticle | Yes | AdminLayout |
| `/admin/articles/:id/edit` | EditArticle | Yes | AdminLayout |
| `*` | Redirect to `/` | No | — |

### Redirect Rules (per information-architecture.md)

| Condition | Behavior |
|-----------|----------|
| Unauthenticated access to `/admin/*` (except `/admin/login`) | Redirect to `/admin/login?redirect=<original_url>` |
| Successful login | Redirect to `redirect` param URL, or `/admin` |
| Invalid category slug | ErrorBanner "分类不存在" |
| Invalid article ID | ErrorBanner "文章未找到" (404) |
| Unknown route | Redirect to `/` |

---

## API Integration

All API calls go through `src/services/api.js`, which provides:

- `listArticles(params)` — GET /api/articles
- `getArticle(id)` — GET /api/articles/:id
- `getRelatedArticles(id)` — GET /api/articles/:id/related
- `listCategories()` — GET /api/categories
- `login(username, password)` — POST /api/auth/login
- `getCurrentUser()` — GET /api/auth/me (authenticated)
- `listAdminArticles(params)` — GET /api/admin/articles (authenticated)
- `createArticle(data)` — POST /api/admin/articles (authenticated)
- `getAdminArticle(id)` — GET /api/admin/articles/:id (authenticated)
- `updateArticle(id, data)` — PUT /api/admin/articles/:id (authenticated)
- `deleteArticle(id)` — DELETE /api/admin/articles/:id (authenticated)
- `healthCheck()` — GET /api/health

The Vite dev server proxies `/api/*` to `http://localhost:3000`.

---

## Key Implementation Details

### ArticleCard Skeleton Loading

- Image zone: gray rectangle (280x180px desktop, full-width 16:9 mobile)
- Text zones: pulsing gray bars at specific widths (title 70%, date 30%, excerpt 90%/60%)
- CSS shimmer animation: left-to-right gradient sweep, 1.5s infinite cycle

### Mobile Hamburger Drawer

- Opens: overlay fades in (200ms), drawer slides from left (300ms)
- Closes: reverse animation, or on navigation
- Focus trap: Tab cycles within drawer, Escape closes
- Body scroll locked during open

### Rich Text Editor

- Uses contentEditable with execCommand
- Toolbar: Bold, Italic, H2, H3, UL, OL, Blockquote, Link, Image
- Keyboard shortcuts: Ctrl+B, Ctrl+I
- Toolbar sticky below admin header
- Sanitized HTML output matches ArticleDetail rendering styles

### Form Validation (Create/Edit Article)

| Field | Rule | Error Message |
|-------|------|---------------|
| Title | Required, max 200 chars | "请输入文章标题" / "标题不能超过200个字符" |
| Category | Required (not placeholder) | "请选择文章分类" |
| Body | Required, min 10 chars | "请输入正文内容" / "正文内容至少10个字符" |
| Cover URL | If provided, must start with https:// | "请输入有效的URL地址，以https://开头" |
| Excerpt | If provided, max 300 chars | "摘要不能超过300个字符" |

### Delete Flow

1. User clicks "删除" button
2. DeleteConfirmDialog modal opens with article title
3. Focus trapped in dialog
4. Confirm: API call with loading state, then article removed, toast shown
5. Cancel or Escape: dialog closes, focus returns to trigger button

---

## Post-Review Fixes (2026-06-20)

### Fixes Applied (from Review & QA Defect Reports)

**Critical/High:**

1. **Search Term Highlighting** (Review #1, DEF-2)
   - Added `import { highlightText }` to ArticleCard.jsx
   - Title and excerpt now use `highlightText()` when `searchKeyword` prop is provided
   - Added `.title mark` and `.excerpt mark` CSS to ArticleCard.module.css with yellow background per design spec

2. **Duplicate HTML IDs on ArticleCard** (Review #6)
   - Removed all static `id` attributes from ArticleCard.jsx: `article-card`, `article-card-thumbnail`, `article-card-category-badge`, `article-card-title`, `article-card-date`, `article-card-excerpt`
   - CSS class names remain sufficient for styling and testing

3. **Empty Search Query Returns All Articles** (DEF-1)
   - Modified SearchResults.jsx `fetchResults`: empty/whitespace-only query now calls `listArticles()` without the `q` parameter
   - Per AC-4.4 and API contract: empty `q` returns all published articles
   - Updated page title, breadcrumb, and header to display "全部文章" when no keyword

4. **Article Detail Cover Image Placeholder** (DEF-3)
   - Added else branch to the cover image conditional in ArticleDetail.jsx
   - Renders a gray dashed-box placeholder with car silhouette SVG and text "暂无封面图"
   - Added `.coverPlaceholder` CSS to ArticleDetail.module.css

**Medium:**

5. **Search Keyword Min-Length Validation** (DEF-5)
   - Added client-side validation in SearchResults.jsx: single-character searches are blocked
   - Displays "搜索关键词至少需要2个字符" message via EmptyState component
   - Comment documents that server-side validation message already exists in middleware/validate.js

6. **Auth Token Security Documentation** (Review #5)
   - Added extensive SECURITY NOTE comment to `storeAuth()` in api.js
   - Documents XSS vulnerability risk, recommends httpOnly cookies + CSP for production
   - Notes acceptability for MVP/demo phase

**Low:**

7. **Category Empty State Wording** (DEF-6)
   - Changed EmptyState title from "该分类下暂无文章" to "暂无文章" in Category.jsx
   - Moved old title text to subtitle, matching acceptance criteria AC-1.2

8. **Duplicated Toast ID** (Review #19)
   - Removed static `id` attributes from individual toast items in Toast.jsx: `id="toast"`, `id="toast-icon"`, `id="toast-message"`, `id="toast-close"`
   - The container-level `id="toast-container"` is retained (only one instance exists)
