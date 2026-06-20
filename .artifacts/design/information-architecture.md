# Information Architecture

## Car News Vertical Website (汽车新闻垂类网站)

---

## Page Hierarchy

```
Car News Vertical Website
├── Public Site (前台)
│   ├── Home Page (首页)
│   │   └── Article Detail Page (文章详情页)
│   ├── Category Page (分类页)
│   │   └── Article Detail Page (文章详情页)
│   └── Search Results Page (搜索结果页)
│       └── Article Detail Page (文章详情页)
│
└── Admin Panel (后台管理)
    ├── Login Page (登录页)
    ├── Dashboard (文章管理列表)
    ├── Create Article (新建文章)
    └── Edit Article (编辑文章)
```

---

## URL Structure

| Page | Route Path | Description |
|---|---|---|
| Home | `/` | Public homepage showing latest articles from all categories |
| Category | `/category/:slug` | Articles filtered by category slug (`xinche-fabu`, `pingce`, `xingye-xinwen`, `jishu`) |
| Search Results | `/search` | Search results with query parameter `?q=keyword` |
| Article Detail | `/article/:id` | Full article reading view |
| Admin Login | `/admin/login` | Admin authentication page |
| Admin Dashboard | `/admin` | Article management list with status indicators |
| Create Article | `/admin/articles/new` | Rich text editor for new articles |
| Edit Article | `/admin/articles/:id/edit` | Rich text editor for existing articles |

### Category Slugs

| Category (Chinese) | Slug | English |
|---|---|---|
| 新车发布 | `xinche-fabu` | New Car Releases |
| 评测 | `pingce` | Reviews |
| 行业新闻 | `xingye-xinwen` | Industry News |
| 技术 | `jishu` | Technology |

### Search URL Pattern

- Base path: `/search`
- Query parameter: `q` (search keyword)
- Optional parameters: `category` (comma-separated slugs), `dateFrom`, `dateTo` (ISO date strings), `page` (page number)
- Example: `/search?q=宝马&category=xinche-fabu&page=1`

---

## Navigation Structure

### Public Site Navigation

**Primary Navigation (Top Bar, persistent across all public pages)**

- Logo (left-aligned, links to Home `/`)
- Category links (desktop: horizontal; mobile: collapsed into hamburger menu)
  - 新车发布 → `/category/xinche-fabu`
  - 评测 → `/category/pingce`
  - 行业新闻 → `/category/xingye-xinwen`
  - 技术 → `/category/jishu`
- Search bar (right-aligned on desktop, inside hamburger drawer on mobile)
- Hamburger menu icon (mobile only, toggle to reveal category links and search)

**Secondary Navigation (contextual)**

- Breadcrumb trail on Article Detail pages: 首页 > [Category Name] > [Article Title]
- Breadcrumb trail on Category pages: 首页 > [Category Name]
- Breadcrumb trail on Search Results: 首页 > 搜索结果: "[query]"

**Footer (all public pages)**

- Site name and brief tagline
- Four category links (repeated for easy access)
- Copyright notice

### Admin Panel Navigation

**Admin Top Bar (persistent across all admin pages, except Login)**

- "返回前台" link (navigates to `/`)
- Current admin username display
- "退出登录" (logout) button

**Admin Sidebar (desktop) / Bottom Tab Bar (mobile)**

- 文章管理 (Article Management) → `/admin`
- 新建文章 (Create Article) → `/admin/articles/new`

---

## Content Organization

### Home Page (`/`)

- **Hero Section** (newest published article, large featured display)
  - Cover image
  - Category badge
  - Title (linked to article detail)
  - Publish date
  - Excerpt (first 150 characters)
- **Latest Articles Feed** (paginated, 10 per page, sorted by publish date descending)
  - For each article card:
    - Thumbnail image
    - Category badge
    - Title (linked to article detail)
    - Publish date
    - Excerpt
- **Pagination Controls** (bottom of feed, only visible when total pages > 1)

### Category Page (`/category/:slug`)

- **Category Header**
  - Category name in Chinese
  - Brief category description (static)
- **Filter Bar**
  - Date range filter (from date — to date)
  - Active filter chips (individually removable)
  - "清除筛选" (clear all filters) button
- **Article List** (paginated, 10 per page, filtered by category, sorted by publish date descending)
  - Same card format as Home Page
- **Pagination Controls**

### Search Results Page (`/search`)

- **Search Header**
  - Displayed query: 搜索结果: "[keyword]"
  - Result count: 共 N 篇文章
- **Filter Bar**
  - Category checkboxes/dropdown
  - Date range filter
  - Active filter chips
  - "清除筛选" button
- **Article List** (paginated, 10 per page)
  - Same card format as Home Page
  - Search term highlighting in title and excerpt (when applicable)
- **Empty State** (when no results): "未找到与"[keyword]"相关的文章" with suggestions to try different keywords

### Article Detail Page (`/article/:id`)

- **Breadcrumbs**
- **Article Header**
  - Title (h1)
  - Author name
  - Publish date (formatted as YYYY年MM月DD日)
  - Category badge
- **Cover Image** (full-width, responsive)
- **Article Body** (rich text HTML subset: h1-h3, p, ul, ol, li, img, strong, em, a, blockquote)
- **Related Articles** (Could Have, US-10) — up to 5 articles from the same category
- **Back to Category link**

### Admin Login Page (`/admin/login`)

- Centered login card
  - Site logo/name (汽车新闻管理后台)
  - Username input field
  - Password input field
  - "登录" (Login) submit button
  - Error message display area
- No public navigation (isolated admin page)

### Admin Dashboard (`/admin`)

- **Page Header**: "文章管理" (Article Management)
- **Action Bar**
  - "新建文章" button → `/admin/articles/new`
  - Sort controls: by date (default) or by category
- **Article Table** (paginated, 10 per page)
  - Columns: Title, Category, Status (已发布/草稿), Publish Date, Actions (Edit, Delete)
  - Each row is an article entry
  - Status indicator: green badge for 已发布, gray badge for 草稿
  - Edit button → `/admin/articles/:id/edit`
  - Delete button → triggers confirmation dialog
- **Pagination Controls**
- **Empty State**: "暂无文章，点击新建文章开始发布内容"

### Create Article Page (`/admin/articles/new`)

- **Page Header**: "新建文章"
- **Article Form**
  - Title input (text, required)
  - Category selector (dropdown/radio, required, one of the 4 categories)
  - Cover Image URL input (text, optional)
  - Excerpt textarea (optional, auto-generated from body if empty)
  - Body rich text editor (required, supports HTML subset)
  - Status toggle: 草稿 (Draft) / 已发布 (Published)
- **Action Buttons**
  - "发布" (Publish) / "保存草稿" (Save Draft) — primary button
  - "取消" (Cancel) — secondary button, returns to Dashboard

### Edit Article Page (`/admin/articles/:id/edit`)

- **Page Header**: "编辑文章" (with article title as sub-header)
- **Article Form** (same fields as Create, pre-populated with existing data)
- **Action Buttons**
  - "保存" (Save) — primary button
  - "取消" (Cancel) — returns to Dashboard
  - "删除文章" (Delete) — danger button, triggers confirmation dialog
- **Delete Confirmation Dialog** (modal overlay)
  - Message: "确定要删除这篇文章吗？此操作不可撤销。"
  - "确认删除" (Confirm, danger) and "取消" (Cancel) buttons

---

## Redirect Rules

| Condition | Redirect Target |
|---|---|
| Unauthenticated access to any `/admin/*` route except `/admin/login` | `/admin/login` with `?redirect=<original_url>` |
| Successful admin login | The `redirect` query parameter URL, or `/admin` if none |
| Invalid article ID on `/article/:id` | Home page `/` or custom 404 page |
| Invalid category slug on `/category/:slug` | Home page `/` or custom 404 page |

---

## Responsive Breakpoints

| Breakpoint | Min Width | Max Width | Target Device |
|---|---|---|---|
| Small mobile | 320px | 479px | Small phones |
| Mobile | 480px | 767px | Large phones |
| Tablet | 768px | 1023px | Tablets, small laptops |
| Desktop | 1024px | 1439px | Laptops, desktops |
| Large desktop | 1440px+ | — | Large monitors |

At mobile breakpoints (<768px):
- Public navigation: hamburger menu with slide-out drawer containing category links and search bar
- Pagination: simplified to Previous/Next buttons with page indicator (not full numbered list)
- Admin sidebar: hidden; bottom tab bar for primary navigation
- Article cards: stacked vertically, full width
- Admin article table: switches to card layout (one card per article)

At tablet breakpoints (768px-1023px):
- Public navigation: horizontal category links visible, search bar in nav
- Pagination: shortened numbered list (current page +/- 2)
- Admin sidebar: visible as narrow icon-only sidebar

At desktop breakpoints (1024px+):
- Full navigation, full pagination, full admin sidebar with labels
- Article detail: max-width container (~800px) centered for optimal reading
