# Product Requirements Document (PRD)

## Car News Vertical Website (汽车新闻垂类网站)

---

## Project Goal

Build a specialized, responsive automotive news platform that allows car enthusiasts to discover, browse, search, and read categorized car news articles, while providing content editors with a secure interface to manage article publication.

---

## Success Metrics

| Metric | Target | Measurement Method |
|---|---|---|
| Page load time (article list) | Under 2 seconds on 4G mobile | Lighthouse / WebPageTest |
| Page load time (article detail) | Under 1.5 seconds on 4G mobile | Lighthouse / WebPageTest |
| Search response time | Under 500ms for result sets up to 1000 articles | API response timing |
| Admin article publish flow | Under 3 steps from creation to published | Usability test count |
| Mobile responsiveness | No horizontal scroll, readable text without zoom on 320px-wide viewport | Manual QA on real devices and emulators |
| Category navigation accuracy | 100% of articles tagged with a category appear under that category | Automated test assertion |

---

## Target Users

### Persona 1: Car Enthusiast (Primary Reader)
- **Description**: An individual passionate about automobiles who visits the site regularly to stay informed. They want fast access to the latest news in specific categories, and they expect a smooth reading experience on both phone and desktop.
- **Motivations**: Discover new car releases, read expert reviews, follow industry trends, learn about automotive technology.
- **Pain Points**: Generic news sites bury car content; hard to find Chinese-language automotive news in one place; slow mobile experiences.

### Persona 2: Content Editor (Admin)
- **Description**: A journalist or editor responsible for writing, editing, categorizing, and publishing car news articles. They need a straightforward admin panel to manage content efficiently.
- **Motivations**: Publish timely articles, maintain accurate categorization, edit existing content to correct errors, manage the article lifecycle.
- **Pain Points**: Complex CMS interfaces slow down publishing; lack of clear category assignment leads to disorganized content.

### Persona 3: Casual Visitor
- **Description**: A person who arrives at the site via a search engine link or social media share. They have no prior engagement with the platform and judge the site's credibility within seconds.
- **Motivations**: Quickly assess whether the site has relevant, up-to-date car news.
- **Pain Points**: Cluttered landing pages; unclear navigation; slow loading drives them away.

---

## In-Scope Features

### 1. Article Browsing by Category
Users can browse articles organized under four predefined categories: New Car Releases (新车发布), Reviews (评测), Industry News (行业新闻), and Technology (技术). Each category page displays a paginated list of article summaries (title, publish date, excerpt, thumbnail image).

### 2. Full Article Reading
Users can click any article summary to view the complete article. The article detail page displays the full title, author, publish date, category, cover image, and body content rendered with rich text formatting (headings, paragraphs, lists, inline images).

### 3. Keyword Search
Users can enter a keyword into a search bar to find articles matching the query. Search matches against article titles and body text. Results are displayed in the same paginated list format as category browsing, with the search term highlighted or indicated.

### 4. Filter by Category and Date
Users can refine article listings by selecting one or more category filters and/or a date range. Filters can be combined with keyword search. Active filters are clearly displayed and individually removable.

### 5. Responsive Design
The entire site (public-facing pages and admin panel) adapts to viewport widths from 320px (small mobile) to 1440px+ (desktop). Navigation collapses to a hamburger menu on mobile. Article text is legible without horizontal scrolling or zooming at all breakpoints.

### 6. Content Management System (Admin Panel)
Authenticated editors can perform full CRUD operations on articles:
- **Create**: Write a new article with title, body content (rich text), category assignment, cover image URL, and optional excerpt.
- **Read**: View a list of all articles with status indicators (published/draft), sortable by date or category.
- **Update**: Edit any field of an existing article, including changing its published/draft status.
- **Delete**: Remove an article permanently with a confirmation step to prevent accidental deletion.

### 7. Admin Authentication
Content editors authenticate with username and password to access the admin panel. Sessions are managed via secure token-based authentication. Failed login attempts are rate-limited. Unauthenticated users are redirected to the login page when accessing any admin route.

### 8. Paginated Article Lists
All article listing pages (homepage, category pages, search results, admin article list) display a configurable number of articles per page (default: 10) with numbered page navigation controls showing current page, total pages, and previous/next links.

---

## Out of Scope

The following features are explicitly excluded from the initial release:

1. **Reader user accounts and profiles** -- Readers browse anonymously; no registration, login, or personalization for consumers.
2. **User comments and discussion threads** -- No commenting system on articles.
3. **Social media sharing buttons** -- No built-in share-to-WeChat/Weibo/Twitter functionality.
4. **Video or multimedia content hosting** -- Articles may embed external video links but the platform does not host or transcode video.
5. **Email newsletter subscription** -- No email collection or newsletter distribution.
6. **Push notifications** -- No browser or mobile push notification system.
7. **Advertisement placement and monetization** -- No ad slots, ad management, or monetization features.
8. **Multi-language support** -- The site is Chinese-language only. No i18n framework or translation layer.
9. **Analytics dashboard** -- No page-view or user-behavior analytics.
10. **RSS / Atom feed generation** -- No syndication feeds.
11. **Article version history and draft autosave** -- No revision tracking or automatic draft saving.
12. **Image upload and asset management** -- Images are referenced via external URLs only. No file upload, resizing, or CDN integration.
13. **Multi-author permissions and roles** -- A single admin role covers all content management. No role-based access control beyond "authenticated editor" vs. "anonymous visitor."
14. **SEO meta tag management** -- Article pages use the article title as the page title. Custom meta descriptions, Open Graph tags, and structured data are out of scope.

---

## Technical Constraints

| Constraint | Details |
|---|---|
| Architecture | Decoupled frontend (SPA) and backend (REST API). Communication via JSON over HTTPS. |
| API Specification | Backend must produce an OpenAPI 3.0 schema (`api-schema.yaml`) before frontend development begins. |
| Supported Browsers | Latest 2 versions of Chrome, Firefox, Safari, and Edge. Internet Explorer is not supported. |
| Mobile Support | Responsive layout must function on iOS Safari (latest 2 versions) and Android Chrome (latest 2 versions). |
| Accessibility | WCAG 2.1 Level AA compliance required (color contrast, keyboard navigation, semantic HTML, alt text for images). |
| Language | All user-facing text in Simplified Chinese (zh-CN). |
| Content Format | Article body content stored as rich text (HTML subset: h1-h3, p, ul, ol, li, img, strong, em, a, blockquote). |
| Performance Budget | Total page weight under 1MB on first load; Time to Interactive under 3 seconds on 4G. |

---

## Assumptions

1. Article images are provided as external URLs (hosted on a CDN or image service); the platform does not handle image uploads.
2. A single admin role is sufficient for content management; no need for granular role-based permissions in MVP.
3. Four article categories (new car releases, reviews, industry news, technology) are fixed for MVP. Admin cannot create or delete categories through the UI.
4. The target audience reads Simplified Chinese; no multi-language requirement exists.
5. Admin authentication uses username+password with token-based session management. No SSO, OAuth, or social login is required.
6. Search is a simple keyword match against article title and body text; no full-text search engine (Elasticsearch, etc.) is required for MVP.
7. The platform is a standalone greenfield project with no existing systems to integrate with.
8. Article excerpt is optional; if not provided, the first 150 characters of the body text are used as the excerpt.
