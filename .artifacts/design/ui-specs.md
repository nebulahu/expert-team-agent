# UI Specifications

## Car News Vertical Website (汽车新闻垂类网站)

---

## Design System Overview

### Color Palette

| Token | Hex | Usage |
|---|---|---|
| Primary Blue | `#1A56DB` | Links, buttons, active nav, category badges, focus rings |
| Primary Dark | `#0B2B6F` | Primary button hover, active states |
| Primary Light | `#EBF0FA` | Selected/hover backgrounds |
| Text Primary | `#1A1A2E` | Body text, headings |
| Text Secondary | `#6B7280` | Dates, metadata, excerpts, captions |
| Text Muted | `#9CA3AF` | Placeholder text, disabled states |
| Background White | `#FFFFFF` | Page background, cards |
| Background Gray | `#F8F9FA` | Alternating backgrounds, footer |
| Border Light | `#E5E7EB` | Card borders, dividers, input borders |
| Error Red | `#DC2626` | Error messages, delete buttons, validation errors |
| Success Green | `#059669` | Published status badge, success messages |
| Warning Orange | `#D97706` | Draft status badge |
| Skeleton Gray | `#E5E7EB` / `#F3F4F6` | Loading skeleton animation |

### Typography

| Token | Font | Size | Weight | Line Height |
|---|---|---|---|---|
| Heading XL | PingFang SC, Microsoft YaHei, sans-serif | 32px / 2rem | 700 | 1.3 |
| Heading L | PingFang SC, Microsoft YaHei, sans-serif | 24px / 1.5rem | 700 | 1.35 |
| Heading M | PingFang SC, Microsoft YaHei, sans-serif | 20px / 1.25rem | 600 | 1.4 |
| Heading S | PingFang SC, Microsoft YaHei, sans-serif | 16px / 1rem | 600 | 1.5 |
| Body L | PingFang SC, Microsoft YaHei, sans-serif | 16px / 1rem | 400 | 1.75 |
| Body M | PingFang SC, Microsoft YaHei, sans-serif | 14px / 0.875rem | 400 | 1.7 |
| Body S | PingFang SC, Microsoft YaHei, sans-serif | 12px / 0.75rem | 400 | 1.6 |
| Caption | PingFang SC, Microsoft YaHei, sans-serif | 12px / 0.75rem | 500 | 1.5 |

### Spacing Scale

`4px, 8px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 64px, 80px`

### Border Radius

- Small: `4px` (badges, small buttons, input fields)
- Medium: `8px` (cards, modals, larger buttons)
- Large: `12px` (hero image containers)

### Shadows

| Name | Value | Usage |
|---|---|---|
| Card | `0 1px 3px rgba(0,0,0,0.08), 0 1px 2px rgba(0,0,0,0.06)` | Article cards |
| Elevated | `0 4px 6px rgba(0,0,0,0.07), 0 2px 4px rgba(0,0,0,0.06)` | Navigation, modals |
| Drawer | `-4px 0 20px rgba(0,0,0,0.15)` | Mobile hamburger drawer |

### Focus Indicator

- `3px solid #1A56DB` outline, offset 2px from element edge
- Applied to all interactive elements (links, buttons, inputs, select menus)

---

## Shared Components

### Component: PublicHeader

**Purpose**: Persistent top navigation bar for all public pages.

**Layout Zones**:
- **Left**: Logo (text: "汽车资讯" with a small car icon SVG, links to `/`)
- **Center** (Desktop): Four category links horizontally arranged
- **Right** (Desktop): Search bar (text input + magnifying glass icon button)
- **Right** (Mobile): Hamburger menu icon button
- **Bottom**: Thin 1px border-bottom in Border Light color

**Component IDs** (kebab-case):
- `public-header` — root `<header>` element
- `public-header-logo` — logo link
- `public-header-nav` — `<nav>` element containing category links
- `public-header-nav-item-xinche-fabu` through `public-header-nav-item-jishu` — individual nav links
- `public-header-search-form` — search form
- `public-header-search-input` — search text input
- `public-header-search-submit` — search submit button
- `public-header-hamburger` — hamburger menu toggle button (mobile only)
- `public-header-drawer` — slide-out drawer container (mobile only)
- `public-header-drawer-overlay` — backdrop overlay (mobile only)

**5 States**:

1. **Default**: Navigation bar visible at top. Current page's category link gets active styling (Primary Blue underline + bold). Search bar empty with placeholder text "搜索汽车资讯...".

2. **Loading**: No loading state needed for the header itself (static content).

3. **Error**: Not applicable for header navigation (errors render per-page).

4. **Empty**: Not applicable for header.

5. **Success**: After search submission, navigates to `/search?q=query`. Active category link highlighted when on that category's page.

**Responsive Behavior**:
- Desktop (>=768px): Horizontal category links visible. Search bar in header right zone, 240px wide.
- Tablet (768-1023px): Horizontal category links visible, slightly smaller font. Search bar 180px wide.
- Mobile (<768px): Category links hidden. Hamburger icon visible. Search bar hidden. Hamburger tap opens slide-out drawer from left (300px wide, covers 80% of viewport). Drawer contains: category links (stacked vertically), search form (full width), close button at top-right. Drawer overlay is semi-transparent black (rgba(0,0,0,0.4)) — tapping overlay closes drawer.

**Accessibility**:
- `<header role="banner">`
- `<nav aria-label="主导航">`
- Search input: `aria-label="搜索文章"`
- Search button: `aria-label="提交搜索"`
- Hamburger button: `aria-label="打开菜单"` (toggles to `aria-label="关闭菜单"` when open), `aria-expanded="true|false"`, `aria-controls="public-header-drawer"`
- Drawer: `role="dialog"`, `aria-modal="true"`, `aria-label="主导航菜单"`
- All nav links: focusable via keyboard

---

### Component: PublicFooter

**Purpose**: Persistent footer for all public pages.

**Layout Zones**:
- **Top row**: Site name "汽车资讯", brief tagline "专注汽车新闻 · 掌握行业脉动"
- **Middle row**: Four category links in a horizontal row with separators
- **Bottom row**: Copyright "© 2026 汽车资讯 版权所有"

**Component IDs**:
- `public-footer` — root `<footer>` element
- `public-footer-tagline` — tagline text
- `public-footer-category-links` — category link list
- `public-footer-copyright` — copyright line

**5 States**:
- Only Default state applies (static content throughout lifecycle).

**Responsive Behavior**:
- Desktop: Three rows, centered text, category links inline with dot separators.
- Mobile: Stacks vertically, category links each on their own line.

**Accessibility**:
- `<footer role="contentinfo">`
- Category links: `<nav aria-label="页脚导航">`

---

### Component: ArticleCard

**Purpose**: Summary card for an article in listing pages. Reused across Home, Category, Search Results pages.

**Layout Zones**:
- **Thumbnail** (left on desktop, top on mobile): 280x180px image with object-fit cover, border-radius 8px, background skeleton-gray while loading.
- **Content** (right on desktop, below on mobile):
  - Category badge (small pill: Primary Blue background, white text, uppercase category name)
  - Title (Heading S, 2-line clamp, links to `/article/:id`)
  - Publish date (Body S, Text Secondary color, formatted as "2026年6月20日")
  - Excerpt (Body M, Text Secondary color, 3-line clamp)

**Component IDs**:
- `article-card` — root `<article>` element
- `article-card-thumbnail` — thumbnail `<img>`
- `article-card-category-badge` — category badge `<span>`
- `article-card-title` — title link `<a>`
- `article-card-date` — date `<time>`
- `article-card-excerpt` — excerpt `<p>`

**5 States**:

1. **Default**: Full data displayed. Thumbnail loaded, category badge visible, title linked, date formatted, excerpt clamped.

2. **Loading**: Skeleton placeholder shown. Thumbnail zone: pulsing gray rectangle 280x180px. Text zones: pulsing gray bars (title: 70% width, date: 30% width, excerpt: two lines at 90% and 60% width). Skeleton animation: CSS shimmer left-to-right over 1.5s infinite.

3. **Error**: Thumbnail fails to load — show fallback image (generic car silhouette SVG on gray background, with `alt="图片加载失败"`). All text content renders normally (text data is already loaded).

4. **Empty**: Does not apply — if an article has no data it is not rendered at all.

5. **Success**: Not applicable — card renders statefully, not as result of action.

**Responsive Behavior**:
- Desktop (>=768px): Horizontal layout. Thumbnail left, content right. Gap 16px. Card max-width 100%, padded 16px.
- Mobile (<768px): Vertical stack. Thumbnail top, full width, 16:9 aspect ratio. Content below with 12px top margin. Card full width.

**Accessibility**:
- Root: `<article>`, not a generic `<div>`
- Thumbnail: `alt` attribute set to article title (e.g., `alt="文章封面图：宝马新5系全球首发"`)
- Title link: unique, descriptive text (article title itself serves as link text)
- Date: `<time datetime="2026-06-20">` semantic element
- Focus: ArticleCard root receives visible focus ring and is keyboard-focusable as a whole (wrapping the title link behavior)

---

### Component: Pagination

**Purpose**: Page navigation for article lists. Used on Home, Category, Search Results, and Admin Dashboard.

**Layout Zones**:
- **Previous button**: Left arrow icon + "上一页" text
- **Page number buttons**: Numbered buttons (1, 2, 3, ... N), current page highlighted
- **Ellipsis**: "..." between non-adjacent page numbers
- **Next button**: "下一页" text + right arrow icon
- **Page info text** (mobile): "第 X 页，共 N 页"

**Component IDs**:
- `pagination` — root `<nav>` element
- `pagination-prev` — previous page button
- `pagination-next` — next page button
- `pagination-page-{n}` — page number button for page n
- `pagination-info` — page info text (mobile)

**5 States**:

1. **Default**: All page buttons visible. Current page has Primary Blue background, white text. Other pages have transparent background, Text Primary color. Previous hidden on page 1. Next hidden on last page.

2. **Loading**: When navigating to a new page, the article list area shows skeleton loading (handled by parent page), while pagination buttons remain interactive but disable click during loading (`aria-disabled="true"` on transitioning buttons). Cursor changes to `wait` on disabled buttons.

3. **Error**: If page navigation fails (API error), pagination remains unchanged at current page. An error toast/banner appears at top of the content area (handled by parent page). Pagination itself does not change state.

4. **Empty**: When total pages is 1, pagination is not rendered (hidden with `display: none`).

5. **Success**: After successful page navigation, new page number highlighted, previous/next buttons update their disabled state, page scrolls to top of article list (smooth scroll).

**Responsive Behavior**:
- Desktop (>=768px): Full pagination with Previous, numbered pages (show max 7 page buttons with ellipsis for large sets), Next. Centered below article list.
- Mobile (<768px): Simplified. Previous | "第 X/共 N 页" | Next. Buttons larger (min 44x44px touch target).

**Accessibility**:
- Root: `<nav aria-label="文章列表分页">`
- Current page: `aria-current="page"`
- Disabled buttons: `aria-disabled="true"`, `tabindex="-1"`
- Page buttons: `aria-label="第 N 页"`
- Previous: `aria-label="上一页"`
- Next: `aria-label="下一页"`

---

### Component: Breadcrumb

**Purpose**: Contextual breadcrumb trail on Category and Article Detail pages.

**Component IDs**:
- `breadcrumb` — root `<nav>` element
- `breadcrumb-list` — ordered `<ol>`
- `breadcrumb-item` — individual breadcrumb `<li>` element
- `breadcrumb-link` — clickable breadcrumb `<a>`
- `breadcrumb-current` — current page text (not linked)

**Accessibility**:
- `<nav aria-label="面包屑导航">`
- List: `<ol>` with separators via CSS `::after` pseudo-element ("/") or `<span aria-hidden="true">`
- Current page: `aria-current="page"` on the `<li>`

---

### Component: AdminHeader

**Purpose**: Top bar for admin pages (except login).

**Layout Zones**:
- **Left**: "汽车资讯 · 管理后台" text (links to `/admin`)
- **Right**: "欢迎，{username}" label + "退出登录" link/button + "返回前台" link

**Component IDs**:
- `admin-header` — root `<header>` element
- `admin-header-brand` — brand text link
- `admin-header-username` — username display
- `admin-header-back-to-site` — "返回前台" link
- `admin-header-logout` — "退出登录" button

**Responsive**:
- Mobile: Brand text shrinks to "管理后台", username hidden, only icon buttons for back-to-site and logout.

**Accessibility**:
- `<header role="banner">`
- Logout: `aria-label="退出登录"`

---

### Component: AdminSidebar

**Purpose**: Side navigation for admin pages.

**Layout Zones**:
- Navigation links stacked vertically:
  - "文章管理" (icon: document list) → `/admin`
  - "新建文章" (icon: plus circle) → `/admin/articles/new`
- Active page highlighted with Primary Light background and Primary Blue left border accent

**Component IDs**:
- `admin-sidebar` — root `<aside>` element
- `admin-sidebar-nav` — `<nav>` element
- `admin-sidebar-nav-item-dashboard` — 文章管理 link
- `admin-sidebar-nav-item-create` — 新建文章 link

**Responsive**:
- Desktop: Fixed left sidebar, 220px wide, full height below AdminHeader.
- Tablet: Narrow sidebar, 60px wide, icon-only with tooltips.
- Mobile: Hidden. Replaced by bottom tab bar (fixed, full-width, two tabs: "文章" and "新建").

---

### Component: DeleteConfirmDialog

**Purpose**: Modal confirmation before deleting an article.

**Layout Zones**:
- **Overlay**: Semi-transparent black backdrop covering full viewport
- **Dialog box**: Centered white card, 400px max-width
  - Warning icon (triangle with exclamation, centered)
  - Title: "确认删除" (Heading M)
  - Body: "确定要删除文章"[文章标题]"吗？此操作不可撤销。"
  - Button row: "取消" (secondary, gray) + "确认删除" (danger, Error Red background)

**Component IDs**:
- `delete-dialog-overlay` — backdrop overlay
- `delete-dialog` — dialog container, `role="dialog"`
- `delete-dialog-title` — dialog heading
- `delete-dialog-message` — body text
- `delete-dialog-cancel` — cancel button
- `delete-dialog-confirm` — confirm delete button

**States**:
- **Hidden**: `display: none` or removed from DOM
- **Visible/Default**: Dialog displayed, focus trapped inside, body scroll locked
- **Loading**: Confirm button shows spinner, text changes to "删除中...", both buttons disabled
- **Error**: Dialog remains, error message appears above buttons: "删除失败，请稍后重试"
- **Success**: Dialog closes, article removed from list, success toast appears

---

## Page Specifications

---

### Page 1: Home Page (首页)

**Route**: `/`

**Layout Zones**:

```
+------------------------------------------+
| PublicHeader                              |
+------------------------------------------+
| Hero Section                              |
| [Large Cover Image | Category Badge       |
|  Title (h1) | Date | Excerpt | Read Link] |
+------------------------------------------+
| Latest Articles Section                   |
| Section Title: "最新文章"                  |
+------------------------------------------+
| [ArticleCard] [ArticleCard] (grid/cards)  |
| [ArticleCard] [ArticleCard]               |
| ...                                       |
+------------------------------------------+
| Pagination                                |
+------------------------------------------+
| PublicFooter                              |
+------------------------------------------+
```

**Component List**:
- `public-header`
- `hero-section` — featured article display
  - `hero-cover-image` — large cover image (full width, max-height 480px, object-fit cover)
  - `hero-category-badge` — category pill
  - `hero-title` — article title (h1, linked)
  - `hero-date` — publish date
  - `hero-excerpt` — excerpt text (2-line clamp)
  - `hero-read-link` — "阅读全文 →" link
- `article-list-section` — latest articles grid
  - `article-list-title` — "最新文章" heading (Heading L)
  - `article-card` instances (max 10 per page)
- `pagination`
- `public-footer`

**5 States**:

1. **Default**:
   - Hero section displays the most recent published article with full data.
   - Latest articles grid shows next 10 articles (articles 2-11, since #1 is in hero).
   - Pagination at bottom showing total pages.

2. **Loading** (Initial page load):
   - Hero section: skeleton placeholder — large gray rectangle for image (full width, 400px tall), three pulsing bars for title (60% width), one bar for date (20% width), two bars for excerpt (80%, 50%).
   - Article grid: 9 skeleton ArticleCard placeholders in a 3-column grid on desktop, single-column stack on mobile.
   - Pagination: hidden.
   - Skeleton animation: CSS shimmer effect, 1.5s cycle, left-to-right gradient sweep.

3. **Error** (API fails to load articles):
   - Hero section: hidden.
   - Article grid: replaced by error banner.
   - Error banner: centered in content area, contains:
     - Error icon (circle with exclamation mark, 48x48px, Error Red)
     - Message: "加载文章失败，请检查网络连接后重试" (Heading M, Text Primary)
     - Sub-message: "如果问题持续存在，请联系网站管理员" (Body M, Text Secondary)
     - Retry button: "重新加载" (Primary Blue background, white text)
   - Pagination: hidden.

4. **Empty** (No published articles exist):
   - Hero section: hidden.
   - Article grid area shows empty state:
     - Icon: newspaper outline SVG, 64x64px, Text Muted color
     - Title: "暂无文章" (Heading M, Text Primary)
     - Body: "网站内容正在建设中，请稍后再来" (Body M, Text Secondary)
   - Pagination: hidden.

5. **Success** (After page navigation):
   - New articles load into grid with a subtle fade-in animation (opacity 0→1 over 200ms).
   - Scroll position moves to top of `article-list-section` with smooth scroll behavior.
   - Pagination updates to reflect new current page.

**Responsive Behavior**:
- **Desktop (>=1024px)**: Hero image max-height 480px. Article grid 3 columns (3 cards per row). Max-content-width container 1200px centered.
- **Tablet (768-1023px)**: Hero image max-height 360px. Article grid 2 columns. Container width 100% with 24px side padding.
- **Mobile (<768px)**: Hero image max-height 240px, hero title smaller (Heading M). Article grid single column, full width. Card thumbnails full-width with 16:9 aspect ratio.

**Accessibility**:
- `<main role="main">` wrapping hero + article list
- Hero section: `<section aria-label="头条文章">`
- Latest articles: `<section aria-label="最新文章列表">`
- Article title links: descriptive link text (article title itself)
- Page `<title>`: "汽车资讯 - 最新汽车新闻"

---

### Page 2: Category Page (分类页)

**Route**: `/category/:slug`

**Layout Zones**:

```
+------------------------------------------+
| PublicHeader                              |
+------------------------------------------+
| Breadcrumb: 首页 > [Category Name]        |
+------------------------------------------+
| Category Header                           |
| [Category Name (h1)]                      |
| [Category Description (Body L)]           |
+------------------------------------------+
| Filter Bar                                |
| [Date From] [Date To] [清除筛选]          |
| [Active Filter Chips] (if any)            |
+------------------------------------------+
| Article List                              |
| Result count: "共 N 篇文章"                |
| [ArticleCard] [ArticleCard] ...           |
+------------------------------------------+
| Pagination                                |
+------------------------------------------+
| PublicFooter                              |
+------------------------------------------+
```

**Component List**:
- `public-header`
- `breadcrumb`
- `category-header`
  - `category-header-title` — category name (Heading XL)
  - `category-header-description` — static description per category
- `filter-bar`
  - `filter-date-from` — date input (type="date")
  - `filter-date-to` — date input (type="date")
  - `filter-clear` — "清除筛选" button link
  - `filter-chip` — active filter chip (removable, shows filter criterion with X icon)
- `article-list`
  - `article-list-count` — "共 N 篇文章"
  - `article-card` instances
- `pagination`
- `public-footer`

**Filter Bar Details**:
- Date inputs styled as `<input type="date">` with localized calendar picker.
- "清除筛选" visible only when at least one filter is active.
- Active filter chips appear below date inputs:
  - Date range chip: "2026-01-01 至 2026-06-20 ✕"
  - Each chip has an `X` remove button (click removes only that filter).

**5 States**:

1. **Default**:
   - Category name, description, and article list populated.
   - Filter bar with empty date fields (placeholder: "开始日期", "结束日期").
   - Articles displayed in reverse chronological order.
   - Pagination when more than 10 articles in this category.

2. **Loading**:
   - Initial load: title and description visible (static), filter bar visible but inputs disabled (`aria-disabled`).
   - Article grid: skeleton ArticleCard placeholders (same as Home Page loading).
   - Pagination: hidden.

3. **Error**:
   - Article list replaced by error banner (same design as Home Page error state).
   - Message: "加载分类文章失败，请稍后重试" with retry button.
   - Category header and filter bar remain visible.

4. **Empty**:
   - Category header visible.
   - Filter bar visible.
   - Article list shows empty state:
     - Icon: folder-open outline SVG
     - Text: "该分类下暂无文章" (Heading M)
     - Sub-text: "请查看其他分类或稍后再来" (Body M)
   - Pagination hidden.

5. **Success** (After filter applied):
   - Article list reloads with filtered results.
   - Active filter chips appear.
   - Result count updates.
   - Page URL updates with filter query parameters.
   - Smooth fade-in transition on article cards (200ms).

**Responsive Behavior**:
- Same as Home Page for grid layout.
- Filter bar: on mobile, date inputs stack vertically (full width). On desktop, inline row with gap.

**Accessibility**:
- Filter date inputs: `aria-label="开始日期"` and `aria-label="结束日期"`
- Active filter chips: `<button>` with `aria-label="移除筛选：YYYY-MM-DD 至 YYYY-MM-DD"`
- Category description is static per category:
  - 新车发布: "最新汽车发布资讯，第一时间了解新车动态"
  - 评测: "深度汽车评测，专业视角解读车辆性能与体验"
  - 行业新闻: "汽车行业动态、政策解读与市场分析"
  - 技术: "汽车技术前沿，智能驾驶、新能源与车联网"

---

### Page 3: Search Results Page (搜索结果页)

**Route**: `/search?q=keyword`

**Layout Zones**:

```
+------------------------------------------+
| PublicHeader (search bar filled with q)   |
+------------------------------------------+
| Breadcrumb: 首页 > 搜索结果                |
+------------------------------------------+
| Search Header                             |
| "搜索结果：[keyword]" (h1)                 |
| Result count: "共找到 N 篇文章"            |
+------------------------------------------+
| Filter Bar                                |
| [Category Dropdown/Multi-select]          |
| [Date From] [Date To] [清除筛选]          |
| [Active Filter Chips]                     |
+------------------------------------------+
| Article List                              |
| [ArticleCard] (with keyword highlighted)  |
| [ArticleCard] ...                         |
+------------------------------------------+
| Pagination                                |
+------------------------------------------+
| PublicFooter                              |
+------------------------------------------+
```

**Component List**:
- `public-header` — search bar pre-populated with current query
- `breadcrumb`
- `search-header`
  - `search-header-title` — "搜索结果：{keyword}" (Heading XL)
  - `search-header-count` — "共找到 N 篇文章" (Body L, Text Secondary)
- `filter-bar` (same as Category Page, plus category multi-select)
  - `filter-category-select` — category checkboxes or multi-select dropdown
  - `filter-date-from`, `filter-date-to`
  - `filter-clear`
  - `filter-chip` instances
- `article-list` — ArticleCard instances with keyword highlighting
- `pagination`
- `public-footer`

**Search Term Highlighting**:
- In each ArticleCard title and excerpt, instances of the search keyword are wrapped in `<mark>` elements styled with yellow background (`#FEF08A`) and no underline, Text Primary color.

**5 States**:

1. **Default** (Search results exist):
   - Search header shows query and result count.
   - Filter bar visible, category filter as multi-select dropdown.
   - Article cards with keyword highlighting.
   - Pagination if results > 10.

2. **Loading** (Search in progress):
   - On initial search: full-page skeleton (same pattern as Home Page loading, 6 skeleton cards).
   - On filter change within search results: article list shows skeleton, filter bar remains interactive (but firing a new request).
   - Skeleton cards include highlighted-bar simulation (one bar with yellow background).
   - Pagination hidden during load.

3. **Error** (Search or filter request fails):
   - Error banner: "搜索请求失败，请稍后重试" with retry button.
   - Filter bar and search header remain visible.
   - Article list replaced by error state.

4. **Empty** (No results for query):
   - Search header shows: "搜索结果：{keyword}"
   - Count: "共找到 0 篇文章"
   - Empty state illustration: magnifying glass SVG icon, 64x64px, Text Muted.
   - Title: "未找到与"{keyword}"相关的文章" (Heading M)
   - Suggestions (Bulleted list, Body M, Text Secondary):
     - "请检查关键词是否有拼写错误"
     - "尝试使用更简短或更通用的关键词"
     - "尝试使用不同的关键词组合"
     - "浏览分类页面查看所有文章"
   - Filter bar hidden (no filters applicable when no results).
   - "浏览全部分类" button link → `/`.

5. **Success** (Search returned results, or filter refined results):
   - Article list updates with fade-in (200ms opacity transition).
   - Result count updates.
   - URL updates to reflect current query + filters.
   - Scroll to top of results (smooth scroll).

**Responsive Behavior**:
- Filter bar on mobile: category dropdown full width, date inputs stacked.
- On mobile, search header text wraps for long queries.

**Accessibility**:
- Search results: `<section aria-label="搜索结果列表">`
- Result count: `<p aria-live="polite">` (updates dynamically)
- Highlighted search term: `<mark>` semantic element, screen readers announce highlight context
- Empty state suggestions: list with `<ul>` and `<li>`

---

### Page 4: Article Detail Page (文章详情页)

**Route**: `/article/:id`

**Layout Zones**:

```
+------------------------------------------+
| PublicHeader                              |
+------------------------------------------+
| Breadcrumb: 首页 > [Category] > [Title]   |
+------------------------------------------+
| Article Container (max-width 800px)       |
|   Category Badge                          |
|   Title (h1, Heading XL)                  |
|   Meta: Author · Publish Date              |
|   Cover Image (full-width, rounded)       |
|   Article Body (rich text)                |
|   ...content...                           |
+------------------------------------------+
| Related Articles Section                  |
| "相关文章" heading                         |
| [ArticleCard] [ArticleCard] [ArticleCard] |
+------------------------------------------+
| PublicFooter                              |
+------------------------------------------+
```

**Component List**:
- `public-header`
- `breadcrumb`
- `article-detail`
  - `article-detail-category-badge` — category pill
  - `article-detail-title` — article title (h1)
  - `article-detail-meta` — author and date
    - `article-detail-author` — "作者：{author}"
    - `article-detail-date` — `<time>` element
  - `article-detail-cover-image` — full cover image
  - `article-detail-body` — rich text content container
- `related-articles` (Could Have, US-10)
  - `related-articles-title` — "相关文章" heading
  - `article-card` instances (up to 5, same category)
- `public-footer`

**Article Body Rich Text Styles** (CSS scoped to `.article-detail-body`):
- `h2`: Heading L size, 24px top margin, 12px bottom margin
- `h3`: Heading M size, 20px top margin, 8px bottom margin
- `p`: Body L, 1.75 line-height, 16px bottom margin
- `ul, ol`: 24px left padding, 8px bottom margin per item
- `li`: Body L, 4px bottom margin
- `img`: max-width 100%, margin 16px auto, border-radius 8px, `alt` from stored data
- `strong`: bold (700)
- `em`: italic
- `a`: Primary Blue, underline on hover
- `blockquote`: left border 4px solid Primary Blue, padding 12px 20px, background Primary Light, margin 16px 0, italic

**5 States**:

1. **Default**:
   - Full article content rendered. Cover image loaded. Rich text body with proper formatting.
   - Page `<title>` = article title.
   - Related articles section at bottom.

2. **Loading**:
   - Breadcrumb skeleton: short pulsing bar.
   - Title skeleton: wide bar, 80% width.
   - Meta skeleton: two small bars (author: 20%, date: 20%).
   - Cover image skeleton: full-width gray rectangle, 400px tall.
   - Body skeleton: multiple pulsing bars of varying widths (simulating paragraphs: 100%, 90%, 95%, 60%, 100%, 80%).
   - Related articles: hidden during load.

3. **Error** (Article not found or fetch failed):
   - If article ID invalid / 404:
     - Error banner centered in page.
     - Title: "文章未找到" (Heading L).
     - Body: "您访问的文章不存在或已被删除" (Body L, Text Secondary).
     - Action: "返回首页" button link.
   - If network/server error:
     - Title: "加载文章失败" (Heading L).
     - Body: "请检查网络连接后重试" (Body L).
     - Action: "重新加载" retry button.
   - Both cases: related articles hidden.

4. **Empty**: Does not apply — article detail page always has data or an error.

5. **Success**: Not applicable — page renders as loaded, no "success action" beyond rendering.

**Responsive Behavior**:
- Desktop (>=1024px): Article container max-width 800px, centered with generous margins. Cover image max-height 480px. Body font size 16px. Related articles: 3-column grid.
- Tablet (768-1023px): Article container max-width 700px. Cover image max-height 360px. Related articles: 2 columns.
- Mobile (<768px): Article container full-width with 16px side padding. Cover image max-height 240px, full width. Body font size 15px for readability. Meta information stacks vertically. Related articles: single column, full-width cards.

**Accessibility**:
- `<main role="main">` wrapping article
- Article: `<article>` element
- Cover image: `alt="{article title} - 封面图"`
- Inline images in body: `alt` from stored image alt text
- All links in body content: underline on focus for keyboard visibility
- Page `<title>`: `{article title} - 汽车资讯`
- Related articles: `<aside aria-label="相关文章">`

---

### Page 5: Admin Login Page (管理员登录页)

**Route**: `/admin/login`

**Layout Zones**:

```
+------------------------------------------+
| (No PublicHeader, isolated page)          |
+------------------------------------------+
|                                           |
|         Centered Login Card               |
|   +-----------------------------------+   |
|   | 汽车资讯                            |   |
|   | 管理后台 (Heading L)                |   |
|   |                                   |   |
|   | [Username Input]                  |   |
|   | [Password Input]                  |   |
|   | [Error Message Area]              |   |
|   | [    登录按钮  ]                   |   |
|   |                                   |   |
|   +-----------------------------------+   |
|                                           |
+------------------------------------------+
```

**Component List**:
- `login-page` — page wrapper (full viewport height, Background Gray, flexbox centered)
- `login-card` — white card container (400px max-width, border-radius 8px, Card shadow, padding 40px)
  - `login-brand` — "汽车资讯" logo text + "管理后台" sub-text
  - `login-form` — `<form>` element
    - `login-username-label` — "用户名"
    - `login-username-input` — text input, `autocomplete="username"`
    - `login-password-label` — "密码"
    - `login-password-input` — password input, `autocomplete="current-password"`
    - `login-error` — error message container (hidden by default)
    - `login-submit` — "登录" submit button (full width, Primary Blue)
    - `login-attempts-warning` — rate-limit warning (hidden by default)

**5 States**:

1. **Default**:
   - Clean login form with empty fields.
   - Username input focused on page load.
   - "登录" button enabled but validation requires non-empty fields.
   - Footer note: "仅供授权编辑人员使用" (Body S, Text Muted).

2. **Loading** (During authentication request):
   - Submit button disabled, text changes to "登录中...".
   - Button shows a small CSS spinner (rotating circle, 20x20px) beside the text.
   - Both input fields disabled (`disabled` attribute).
   - Cursor: `wait` on button.

3. **Error** (Authentication failed):
   - Error message appears in `login-error` area (red text, Error Red, Body M):
     - Invalid credentials: "用户名或密码错误，请重试" (with remaining attempts count if rate limiting applies).
     - Rate limited: "登录尝试次数过多，请在 X 分钟后重试" with countdown timer.
     - Network error: "无法连接到服务器，请检查网络连接".
   - Input fields cleared (for invalid credentials) or retained (for network error).
   - Submit button re-enabled.
   - Input fields re-enabled.
   - Error message is announced via `aria-live="assertive"`.

4. **Empty**: Not applicable — form has static structure.

5. **Success** (Authentication successful):
   - Login card fades out (200ms opacity transition).
   - Redirect to original destination (`?redirect=` param) or `/admin`.
   - Session token stored in secure HTTP-only cookie or localStorage (implementation detail).
   - No visible success message on login page itself (immediate redirect).

**Responsive Behavior**:
- All breakpoints: Login card centered horizontally and vertically in viewport.
- Mobile (<480px): Card width 90vw, padding reduced to 24px, input font size 16px (prevents iOS zoom on input focus).

**Accessibility**:
- Form: `<form aria-label="管理员登录表单">`
- Username: `<label for="login-username">`, `<input id="login-username" required autocomplete="username">`
- Password: `<label for="login-password">`, `<input id="login-password" type="password" required autocomplete="current-password">`
- Error messages: `<div role="alert" aria-live="assertive">`
- Submit: `aria-label="登录管理后台"`
- Page `<title>`: "管理员登录 - 汽车资讯"

---

### Page 6: Admin Dashboard (文章管理)

**Route**: `/admin`

**Layout Zones**:

```
+------------------------------------------+
| AdminHeader                               |
+------------------------------------------+
| AdminSidebar |  Main Content Area         |
|              |                            |
| [文章管理]    |  "文章管理" (h1)           |
| [新建文章]    |  [新建文章 button]         |
|              |  [Sort Controls]           |
|              |                            |
|              |  Article Table             |
|              |  | Title | Category | ...   |
|              |  | ...   | ...      | ...   |
|              |  | ...   | ...      | ...   |
|              |                            |
|              |  Pagination                |
+------------------------------------------+
```

**Component List**:
- `admin-header`
- `admin-sidebar`
- `dashboard-main`
  - `dashboard-title` — "文章管理" (Heading L)
  - `dashboard-action-bar`
    - `dashboard-create-button` — "新建文章" button (Primary Blue, "+" icon)
    - `dashboard-sort-select` — sort dropdown (按日期排序 / 按分类排序)
  - `dashboard-article-table`
    - Table columns: 标题 (Title), 分类 (Category), 状态 (Status), 发布日期 (Publish Date), 操作 (Actions)
    - `dashboard-table-header` — `<thead>` with column labels
    - `dashboard-table-row` — `<tr>` per article
      - `dashboard-table-cell-title` — article title (linked to edit page?)
      - `dashboard-table-cell-category` — category badge
      - `dashboard-table-cell-status` — status badge (已发布: green, 草稿: orange)
      - `dashboard-table-cell-date` — formatted date
      - `dashboard-table-cell-actions` — "编辑" and "删除" buttons per row
  - `pagination`
  - `delete-confirm-dialog` (hidden by default, shown on delete click)

**5 States**:

1. **Default**:
   - Table populated with articles, sorted by publish date descending (default).
   - Status badges: 已发布 (Success Green bg, white text), 草稿 (Warning Orange bg, white text).
   - "新建文章" button prominent at top-right of action bar.
   - Pagination at bottom.

2. **Loading**:
   - Table body: skeleton rows (5 rows of pulsing gray bars).
   - Each skeleton row: 40% bar (title), 15% bar (category), 12% bar (status), 18% bar (date), 15% bar (actions).
   - "新建文章" button and sort control remain interactive.
   - Pagination hidden during initial load.

3. **Error**:
   - Table replaced by error banner (same pattern as public pages).
   - Message: "加载文章列表失败，请稍后重试".
   - Retry button.
   - "新建文章" button remains available.

4. **Empty** (No articles exist):
   - Table hidden.
   - Empty state illustration: document icon SVG, 64x64px.
   - Title: "暂无文章" (Heading M).
   - Body: "点击"新建文章"按钮开始发布第一篇文章" (Body M, Text Secondary).
   - "新建文章" button prominent and centered.
   - Pagination hidden.

5. **Success** (After delete):
   - Deleted article row removed from table with slide-out animation (300ms ease-out).
   - Success toast appears at top-right of screen:
     - Green left-border accent, white background, Card shadow.
     - Checkmark icon + "文章已成功删除" text.
     - Auto-dismisses after 3 seconds (fade-out 300ms).
     - Close X button for manual dismiss.
   - If table becomes empty after deletion, transition to Empty state.

**Responsive Behavior**:
- Desktop (>=1024px): Full table layout with all 5 columns visible. Sidebar 220px.
- Tablet (768-1023px): Narrow sidebar (60px, icons only). Table hides "作者" column if present, compact layout.
- Mobile (<768px): Sidebar hidden, bottom tab bar instead. Table replaced by card layout: each article is a card showing title, category badge, status badge, date, and action buttons in a row. Pagination simplified.

**Accessibility**:
- Table: `<table>` with `<caption>文章管理列表</caption>` (visually hidden), `<thead>` and `<tbody>`.
- Sort select: `<label for="dashboard-sort">排序方式</label>` + `<select id="dashboard-sort">`.
- Status badges: not just color — include text and screen-reader-only status.
- Delete button: `aria-label="删除文章：{article title}"`.
- Edit button: `aria-label="编辑文章：{article title}"`.
- Page `<title>`: "文章管理 - 管理后台 - 汽车资讯".

---

### Page 7: Create Article Page (新建文章)

**Route**: `/admin/articles/new`

**Layout Zones**:

```
+------------------------------------------+
| AdminHeader                               |
+------------------------------------------+
| AdminSidebar |  Main Content Area         |
|              |                            |
| [文章管理]    |  "新建文章" (h1)           |
| [新建文章]    |                            |
|              |  Article Form              |
|              |  [Title Input]             |
|              |  [Category Select]         |
|              |  [Cover Image URL Input]   |
|              |  [Excerpt Textarea]        |
|              |  [Rich Text Body Editor]   |
|              |  [Status Toggle]           |
|              |                            |
|              |  [发布/保存草稿] [取消]     |
+------------------------------------------+
```

**Component List**:
- `admin-header`
- `admin-sidebar`
- `article-form-page`
  - `article-form-title` — "新建文章" (Heading L)
  - `article-form` — `<form>` element
    - `form-field-title` — label "文章标题" + `<input type="text" required maxlength="200">`
    - `form-field-category` — label "文章分类" + `<select required>` or radio group with 4 options
    - `form-field-cover-image` — label "封面图片URL" + `<input type="url" placeholder="https://...">`
    - `form-field-excerpt` — label "文章摘要 (可选)" + `<textarea maxlength="300" placeholder="留空则自动从正文提取前150字">`
    - `form-field-body` — label "正文内容" + rich text editor (contenteditable or WYSIWYG toolbar)
    - `form-field-status` — label "发布状态" + toggle switch (草稿 / 已发布)
  - `form-actions`
    - `form-action-submit` — primary button (text depends on status: "发布" for 已发布, "保存草稿" for 草稿)
    - `form-action-cancel` — "取消" button (secondary, links to `/admin`)

**Rich Text Editor Toolbar**:
- Buttons: Bold (B), Italic (I), Heading 2 (H2), Heading 3 (H3), Unordered List, Ordered List, Blockquote, Link, Image (insert URL).
- Toolbar positioned as sticky top bar above the editor area.
- Editor area: min-height 300px, border 1px solid Border Light, border-radius 4px, padding 16px.
- Each toolbar button toggles formatting on selected text.

**5 States**:

1. **Default**:
   - Empty form with all fields ready for input.
   - Title input auto-focused on page load.
   - Status toggle default: 草稿.
   - Submit button shows "保存草稿" (matching default status).
   - Category: no pre-selection, placeholder "请选择分类".

2. **Loading** (During article save/submission):
   - Submit button disabled, text: "保存中..." with spinner.
   - All form fields disabled (`disabled`).
   - Cancel button becomes a secondary disabled state.
   - Rich text editor toolbar disabled.
   - Cursor: `wait` on form area.

3. **Error** (Validation or server error):
   - **Client-side validation** (before submit):
     - Title empty: red border on title input, error text "请输入文章标题" below field.
     - Category not selected: red border on category select, error text "请选择文章分类".
     - Body empty: red border on editor, error text "请输入正文内容".
     - Cover URL invalid format: red border, error text "请输入有效的URL地址，以https://开头".
   - **Server error** (after submit):
     - Error banner above form: "保存失败：[error message]" with Error Red background tint.
     - Form fields re-enabled, retain user input.
     - Submit button re-enabled.

4. **Empty**: Not applicable — the form is the interface itself. The "empty" concept is handled by the Default state with empty fields.

5. **Success** (Article saved/created):
   - Brief success indicator: form fades out slightly, checkmark icon appears.
   - After 800ms, redirect to `/admin` (article list) where the new article appears.
   - If status was 已发布, toast on dashboard: "文章已成功发布".
   - If status was 草稿, toast on dashboard: "草稿已保存".

**Responsive Behavior**:
- Desktop (>=1024px): Form max-width 900px, sidebar visible.
- Tablet (768-1023px): Form max-width 100%, narrow sidebar.
- Mobile (<768px): Form full-width with 16px padding. Bottom tab bar instead of sidebar. Rich text editor toolbar becomes compact (icon-only, fewer buttons). Title input full-width. Form actions stacked vertically with full-width buttons.

**Accessibility**:
- Form: `<form aria-label="新建文章表单">`
- All inputs: associated `<label>` elements with `for` attribute matching input `id`.
- Category select: `<select>` with `<option value="">请选择分类</option>` as first option.
- Rich text editor: `aria-label="正文编辑器"`, `role="textbox"`, `aria-multiline="true"`.
- Validation errors: `<span role="alert">` per field, plus `aria-describedby` on the input pointing to the error span.
- Required fields: indicated with red asterisk `*` and `aria-required="true"`.
- Status toggle: `role="switch"`, `aria-checked="true|false"`, `aria-label="发布状态：已发布"` or `aria-label="发布状态：草稿"`.
- Page `<title>`: "新建文章 - 管理后台 - 汽车资讯".

---

### Page 8: Edit Article Page (编辑文章)

**Route**: `/admin/articles/:id/edit`

**Layout Zones**: Identical to Create Article Page, with these differences:
- Page header: "编辑文章" with article title shown as sub-header.
- All form fields pre-populated with existing article data.
- "删除文章" danger button added to the form actions area (left-aligned, separate from save/cancel).
- Submit button always shows "保存" (not "发布" / "保存草稿").

**Component List**: Same as Create Article, plus:
- `article-form-subtitle` — existing article title as sub-header
- `form-action-delete` — "删除文章" danger button (Error Red outline, triggers DeleteConfirmDialog)

**5 States**:

1. **Default**:
   - Form pre-populated with article data.
   - Page header shows "编辑文章" with article title below.
   - Status toggle reflects current publish status.
   - Submit button shows "保存".

2. **Loading** (During page load):
   - Full-page loading state (centered spinner, "加载文章数据..." text).
   - Form not rendered until data is available.
   - If article ID is invalid (404), transition to error state instead.

3. **Error**:
   - **Load error**: "加载文章数据失败" banner with retry button.
   - **Validation error**: Same inline field validation as Create Article.
   - **Save error**: Error banner "保存失败：[error message]" above form, fields re-enabled.
   - **Delete error**: DeleteConfirmDialog shows error message "删除失败，请稍后重试", dialog stays open for retry or cancel.

4. **Empty**: Not applicable — either data loads or errors.

5. **Success**:
   - **Save success**: Brief checkmark animation, redirect to `/admin` with toast "文章已成功更新".
   - **Delete success**: Dialog closes, redirect to `/admin` with toast "文章已成功删除".

**Unique Handling vs. Create**:
- Loading state is a full-page spinner (unlike Create which shows empty form immediately).
- Redirect after save uses `history.back()` or explicit `/admin` navigation.
- The delete flow is unique to Edit (Create has no delete).

**Responsive Behavior**: Same as Create Article Page.

**Accessibility**:
- Same as Create Article Page.
- Delete button: `aria-label="删除当前文章"`, separated from save/cancel by visual divider or spacing.
- Page `<title>`: "编辑文章 - 管理后台 - 汽车资讯".

---

## Toast Notification Component (Global)

**Purpose**: Transient notification for success/error feedback on admin actions.

**Component IDs**:
- `toast-container` — fixed-position container (top-right, z-index 9999)
- `toast` — individual toast notification
  - `toast-icon` — checkmark (success) or X (error) icon
  - `toast-message` — notification text
  - `toast-close` — close button

**Behavior**:
- Slides in from right (300ms ease-out).
- Auto-dismisses after 3 seconds (fade-out 300ms).
- Multiple toasts stack vertically with 8px gap.
- Clicking X dismisses immediately.

**Types**:
- Success: Green left-border (4px), white background, checkmark icon.
- Error: Red left-border (4px), white background, X-circle icon.

**Accessibility**:
- Container: `<div aria-live="polite" aria-atomic="false">`
- Individual toast: `role="status"`

---

## CSS Naming Convention

All component classes follow BEM (Block Element Modifier) with kebab-case:

```
.block-name
.block-name__element
.block-name--modifier
.block-name__element--modifier
```

Examples:
- `.article-card` (block)
- `.article-card__thumbnail` (element)
- `.article-card--loading` (modifier)
- `.article-card__thumbnail--loaded` (element modifier)
- `.dashboard-table-row--draft` (modifier)

This maps directly to React component naming where the block name corresponds to the component name.

---

## Responsive Framework

### Grid System

- 12-column CSS Grid-based layout system.
- Container max-width: 1200px (centered with `margin: 0 auto`).
- Gutter: 16px on mobile, 20px on tablet, 24px on desktop.
- Breakpoints applied via CSS custom properties and media queries.

### Touch Targets

- Minimum touch target size: 44x44px (WCAG 2.1 AA requirement).
- All interactive elements (buttons, links in nav, pagination buttons) meet this minimum.
- Spacing between adjacent touch targets: minimum 8px.

### Font Responsiveness

- Base font size: 16px on all devices.
- Article body on mobile: 15px for slightly improved line length.
- Headings scale proportionally via `clamp()` CSS function (e.g., `font-size: clamp(1.5rem, 2.5vw, 2rem)`).
