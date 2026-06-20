# Acceptance Criteria

## Car News Vertical Website (汽车新闻垂类网站)

---

## Must Have

---

### AC-1: US-1 — Browse Articles by Category

**AC-1.1: Category page displays articles for the selected category**
**Given** the site has published articles in the "Reviews" (评测) category,
**When** the user navigates to the Reviews category page,
**Then** the page displays a list of article summaries (title, publish date, excerpt, thumbnail) belonging exclusively to the Reviews category.

**AC-1.2: Category page shows empty state when no articles exist**
**Given** the "Technology" (技术) category has zero published articles,
**When** the user navigates to the Technology category page,
**Then** the page displays a message reading "暂无文章" (No articles yet) and does not show any article summaries or pagination controls.

**AC-1.3: Category navigation is accessible on all viewports**
**Given** the user is on the homepage or any article listing page,
**When** the user views the site on a viewport width of 320px,
**Then** all four category links are accessible via a hamburger menu or equivalent mobile navigation control, and each link navigates to the correct category page.

**AC-1.4: Category page handles server error gracefully**
**Given** the backend API for the Reviews category returns a 500 error,
**When** the user navigates to the Reviews category page,
**Then** the page displays an error message reading "加载失败，请稍后重试" (Loading failed, please try again later) and a retry button that re-attempts the request.

**Edge Cases**:
- Article is assigned to multiple categories: system should enforce a single category per article; if data somehow contains multiple, display the article under its primary category only.
- Category URL is manipulated to a non-existent slug: display a 404-style message "分类不存在" (Category not found).

---

### AC-2: US-2 — Read Full Article

**AC-2.1: Article detail page displays complete article content**
**Given** a published article exists with title "2026款宝马3系首发", body content containing headings, paragraphs, and an inline image, category "新车发布", author "编辑团队", and publish date "2026-06-15",
**When** the user clicks on the article summary from any listing page,
**Then** the article detail page displays: the full title, author name, publish date formatted as "2026年6月15日", category label, cover image, and all body content rendered as formatted rich text.

**AC-2.2: Article detail page displays placeholder when cover image is missing**
**Given** a published article exists with no cover image URL set,
**When** the user navigates to that article's detail page,
**Then** a placeholder image or gray box with the text "暂无封面图" (No cover image) is displayed in the cover image position, and the rest of the article content renders normally.

**AC-2.3: Article detail page handles non-existent article**
**Given** no article exists with ID "99999",
**When** the user navigates to `/article/99999`,
**Then** the page displays a message "文章不存在或已下架" (Article does not exist or has been removed) and provides a link back to the homepage.

**AC-2.4: Rich text content is safely rendered**
**Given** an article body contains `<script>alert('xss')</script>` within its HTML content,
**When** the article detail page renders the body content,
**Then** the script tag is sanitized and not executed; only allowed HTML tags (h1-h3, p, ul, ol, li, img, strong, em, a, blockquote) are rendered.

**Edge Cases**:
- Article body is empty but article is published: display "暂无正文内容" (No body content) in the content area.
- Article has an extremely long title (over 200 characters): title is displayed without truncation on the detail page but may wrap across multiple lines.

---

### AC-3: US-3 — Admin Create and Publish Article

**AC-3.1: Admin creates and publishes a complete article**
**Given** an authenticated Content Editor is on the admin article creation page,
**When** the editor fills in title "比亚迪汉L评测报告", selects category "评测", writes body content, provides a cover image URL, and clicks "发布" (Publish),
**Then** the article is saved with status "published", appears on the public-facing Reviews category page, and the editor sees a success message "文章发布成功" (Article published successfully).

**AC-3.2: Admin creates a draft article**
**Given** an authenticated Content Editor is on the admin article creation page,
**When** the editor fills in the required fields (title, category) and clicks "保存草稿" (Save Draft),
**Then** the article is saved with status "draft", does NOT appear on any public-facing page, and appears in the admin article list with a "草稿" (Draft) indicator.

**AC-3.3: Article creation fails with missing required fields**
**Given** an authenticated Content Editor is on the admin article creation page,
**When** the editor attempts to publish an article with an empty title field and no category selected,
**Then** the form displays validation errors: "标题不能为空" (Title cannot be empty) next to the title field and "请选择分类" (Please select a category) next to the category selector, and the article is not saved.

**AC-3.4: Article creation fails when unauthenticated**
**Given** a user is not logged in,
**When** the user attempts to POST to the article creation API endpoint,
**Then** the server returns HTTP 401 Unauthorized and the article is not created.

**Edge Cases**:
- Cover image URL is provided but is not a valid URL format: display "封面图URL格式不正确" (Cover image URL format is incorrect).
- Article body exceeds maximum length (e.g., 100,000 characters): display "正文内容超过字数限制" (Body content exceeds character limit).
- Admin session expires during article creation: the submission returns 401 and the editor is redirected to the login page; partially filled form data should be preserved if possible.

---

### AC-4: US-4 — Search Articles by Keyword

**AC-4.1: Search returns matching articles by title**
**Given** a published article titled "特斯拉Model 3新款深度评测" exists,
**When** the user enters "Model 3" into the search bar and submits the search,
**Then** the results page displays the article about Tesla Model 3 in the result list, with the search term visually highlighted in the title.

**AC-4.2: Search returns matching articles by body content**
**Given** a published article titled "2026年行业展望" exists with body text containing the phrase "固态电池技术突破",
**When** the user searches for "固态电池",
**Then** the article appears in search results with a snippet of the body text showing context around the matching term.

**AC-4.3: Search with no matching results displays empty state**
**Given** no published article contains the word "飞行汽车",
**When** the user searches for "飞行汽车",
**Then** the page displays "未找到与"飞行汽车"相关的文章" (No articles found for "飞行汽车") and suggestions to try different keywords.

**AC-4.4: Empty search query returns all articles**
**Given** there are published articles on the site,
**When** the user submits the search form with an empty search bar,
**Then** the page displays all published articles (equivalent to the homepage listing) rather than an error.

**Edge Cases**:
- Search term contains only whitespace: treat as empty query and return all articles.
- Search term contains special regex characters (e.g., `.*`, `[]`, `()`): the search term is escaped and treated as a literal string, not as a pattern.
- Search term is shorter than 2 characters: display "搜索关键词至少需要2个字符" (Search keyword requires at least 2 characters) and do not perform the search.

---

### AC-5: US-5 — Responsive Browsing on Mobile

**AC-5.1: Homepage layout adapts to mobile viewport**
**Given** the user opens the site on a device with a 375px-wide viewport (e.g., iPhone SE),
**When** the homepage loads successfully,
**Then** the navigation collapses into a hamburger menu, article summary cards stack vertically in a single column, text is legible at 16px base font size, and no element overflows causing horizontal scrolling.

**AC-5.2: Article detail page is readable on mobile**
**Given** the user views an article detail page on a 320px-wide viewport,
**When** the page loads,
**Then** the article title is displayed at an appropriate font size (minimum 20px), body text is 16px minimum, images scale down to fit the viewport width, and there is no horizontal scrollbar.

**AC-5.3: Admin panel is usable on tablet**
**Given** an authenticated Content Editor accesses the admin panel on a 768px-wide viewport (e.g., iPad portrait),
**When** the editor creates or edits an article,
**Then** the form fields are wide enough for comfortable text input (minimum 300px width for the body content editor), labels are aligned above their inputs, and all buttons have a minimum touch target size of 44x44px.

**AC-5.4: Touch targets are adequately sized on mobile**
**Given** the user views the site on a touchscreen device,
**When** the user interacts with any clickable element (links, buttons, category tabs, pagination controls),
**Then** each interactive element has a minimum touch target size of 44x44 CSS pixels as measured by browser developer tools.

**Edge Cases**:
- Viewport is rotated from portrait to landscape mid-session: layout reflows without requiring a page refresh; no content is lost or obscured.
- Device has a very large viewport (2560px+): content is center-constrained with a maximum width (e.g., 1200px) to maintain readability; background or whitespace fills the sides.

---

## Should Have

---

### AC-6: US-6 — Filter Articles by Category and Date

**AC-6.1: Filter by single category**
**Given** the user is viewing the homepage with articles from all categories,
**When** the user selects the "新车发布" (New Car Releases) category filter,
**Then** the article list updates to show only articles in the New Car Releases category, and the active filter is displayed as a removable tag or badge.

**AC-6.2: Filter by date range**
**Given** the site has articles published on various dates from 2026-01-01 to 2026-06-20,
**When** the user selects a date range from 2026-06-01 to 2026-06-20,
**Then** only articles published within that date range are displayed in the listing.

**AC-6.3: Combine category filter with date range filter**
**Given** the user has selected the "技术" (Technology) category filter and a date range of 2026-05-01 to 2026-06-20,
**When** the combined filters are applied,
**Then** the article list displays only Technology articles published within May and June 2026.

**AC-6.4: Clear individual filter without affecting others**
**Given** the user has both a category filter and a date range filter active,
**When** the user clicks the remove button on the category filter tag,
**Then** the category filter is removed, the date range filter remains active, and the article list updates to show all categories within the selected date range.

**Edge Cases**:
- Date range where start date is after end date: display validation error "开始日期不能晚于结束日期" (Start date cannot be later than end date) and do not apply the filter.
- Filter combination produces zero results: display "没有符合筛选条件的文章" (No articles match the filter criteria) with a button to clear all filters.
- Future date selected in date range: allow but display zero results since no articles are published in the future.

---

### AC-7: US-7 — Admin Edit Existing Article

**AC-7.1: Admin updates article title and category**
**Given** an authenticated Content Editor views an existing article in the admin edit form,
**When** the editor changes the title from "旧标题" to "新标题", changes the category from "评测" to "行业新闻", and clicks "保存" (Save),
**Then** the article is updated with the new title and category, and a success message "文章更新成功" (Article updated successfully) is displayed.

**AC-7.2: Admin changes article status from draft to published**
**Given** a draft article exists in the admin panel,
**When** the editor opens the article for editing and clicks "发布" (Publish),
**Then** the article status changes to "published", and the article becomes visible on the public-facing category page within 5 seconds of a page refresh.

**AC-7.3: Admin edit fails with invalid data**
**Given** an authenticated Content Editor is editing an existing article,
**When** the editor clears the title field and attempts to save,
**Then** the form displays the validation error "标题不能为空" (Title cannot be empty), the article is not updated, and the original title remains intact.

**AC-7.4: Admin attempts to edit a non-existent article**
**Given** an authenticated Content Editor navigates to the edit URL for article ID "99999" which does not exist,
**When** the page attempts to load the article data,
**Then** the admin panel displays "文章不存在" (Article does not exist) and provides a link back to the article list.

**Edge Cases**:
- Two editors attempt to edit the same article simultaneously: the last save wins; no merge conflict detection or locking is implemented for MVP.
- Editor changes cover image URL to an empty string: the article saves with no cover image, and a placeholder is shown instead.
- Admin session expires during an edit: upon save attempt, the response returns 401, the editor is redirected to login, and unsaved changes may be lost.

---

### AC-8: US-8 — Paginate Through Article Lists

**AC-8.1: Pagination controls display correct page count**
**Given** there are 25 published articles and the page size is set to 10,
**When** the user views any article listing page,
**Then** pagination controls show 3 pages (numbered 1, 2, 3) with Previous and Next buttons, and page 1 displays articles 1-10.

**AC-8.2: Previous and Next buttons navigate correctly**
**Given** the user is on page 2 of a 3-page article listing,
**When** the user clicks "上一页" (Previous),
**Then** the browser navigates to page 1 and the Previous button becomes disabled or hidden.
**When** the user clicks "下一页" (Next),
**Then** the browser navigates to page 3 and the Next button becomes disabled or hidden.

**AC-8.3: Direct page number navigation works**
**Given** the user is viewing an article listing with 5 pages,
**When** the user clicks on the page number "4" in the pagination controls,
**Then** the page navigates to page 4, the "4" button is visually highlighted as the active page, and the URL updates to include the page parameter (e.g., `?page=4`).

**AC-8.4: Single-page listing hides pagination**
**Given** there are 7 published articles (fewer than the 10-per-page limit),
**When** the user views the article listing,
**Then** the pagination controls are not displayed, and all 7 articles are shown on a single page.

**Edge Cases**:
- User manually navigates to `?page=999` which exceeds total pages: display page 1 (or the last valid page) with a brief notice "已跳转到有效页面" (Redirected to a valid page).
- User manually navigates to `?page=-1` or `?page=abc`: treat as page 1.
- Page size is configured to 0 or a negative number in the API: backend defaults to 10 articles per page.

---

## Could Have

---

### AC-9: US-9 — Admin Delete Article

**AC-9.1: Admin deletes an article with confirmation**
**Given** an authenticated Content Editor is viewing the admin article list,
**When** the editor clicks the delete button on an article, confirms the action in a dialog that reads "确定要删除这篇文章吗？此操作不可撤销" (Are you sure you want to delete this article? This action cannot be undone), and clicks "确认删除" (Confirm Delete),
**Then** the article is permanently removed from the database, disappears from the admin list, and is no longer accessible on any public-facing page.

**AC-9.2: Admin cancels article deletion**
**Given** an authenticated Content Editor is viewing the admin article list and clicks the delete button on an article,
**When** the confirmation dialog appears and the editor clicks "取消" (Cancel) or closes the dialog,
**Then** the article is not deleted and remains visible in the admin list and on the public site.

**AC-9.3: Deleting an article that is already deleted returns an error**
**Given** article ID "42" has already been deleted,
**When** an admin sends a delete request for article ID "42" (e.g., via a stale page or double-click),
**Then** the server returns an error response with message "文章不存在或已被删除" (Article does not exist or has already been deleted), and the admin panel displays this message without crashing.

**AC-9.4: Delete is not allowed when unauthenticated**
**Given** a user is not logged in,
**When** the user sends a DELETE request to the article API endpoint,
**Then** the server returns HTTP 401 Unauthorized and the article is not deleted.

**Edge Cases**:
- Admin deletes the only article in a category: the category page displays its normal empty state "暂无文章" (No articles yet).
- Delete request times out due to network issues: display "删除失败，请检查网络连接后重试" (Delete failed, please check your network connection and try again), and the article remains intact.

---

### AC-10: US-10 — View Related Articles on Detail Page

**AC-10.1: Related articles display same-category articles**
**Given** the user is reading an article in the "技术" (Technology) category,
**When** the article detail page loads,
**Then** a "相关文章" (Related Articles) section appears at the bottom displaying up to 5 other published articles from the Technology category, excluding the current article, ordered by publish date descending.

**AC-10.2: Related articles section is hidden when no related articles exist**
**Given** the user is reading the only published article in the "行业新闻" (Industry News) category,
**When** the article detail page loads,
**Then** the "相关文章" (Related Articles) section is not displayed (no empty heading, no empty container).

**AC-10.3: Related article links navigate correctly**
**Given** the user is reading an article and a related article titled "电池技术新突破" is displayed in the related articles section,
**When** the user clicks on the related article title,
**Then** the browser navigates to the detail page of "电池技术新突破", and that page loads with its own set of related articles.

**Edge Cases**:
- Current article has no category assigned: no related articles section is displayed.
- More than 5 related articles exist: only the 5 most recent are shown.

---

### AC-11: US-11 — Admin View All Articles with Status Indicators

**AC-11.1: Admin article list shows all articles with status**
**Given** the site has 3 published articles and 2 draft articles,
**When** an authenticated Content Editor views the admin article list,
**Then** all 5 articles are displayed with a visible status indicator: "已发布" (Published) in green for published articles and "草稿" (Draft) in gray/orange for drafts.

**AC-11.2: Admin article list can be sorted by publish date**
**Given** the admin article list is displayed,
**When** the editor clicks the "发布日期" (Publish Date) column header,
**Then** the articles reorder by publish date in descending order (newest first). Clicking again reverses to ascending order (oldest first).

**AC-11.3: Admin article list can be sorted by category**
**Given** the admin article list is displayed,
**When** the editor clicks the "分类" (Category) column header,
**Then** articles are grouped and sorted alphabetically by category name.

**AC-11.4: Admin article list handles empty state**
**Given** no articles have been created yet,
**When** the admin views the article list,
**Then** the page displays "暂无文章，点击"新建文章"开始创作" (No articles yet, click "New Article" to start writing) with a prominent button to create the first article.

**Edge Cases**:
- Article list contains over 100 articles: the admin list is paginated with the same page size as the public listing (10 per page).
- Admin filters by status (published only): only published articles appear; drafts are hidden. The filter state is reflected in the UI.

---

## Won't Have (This Release)

Note: The following acceptance criteria are included for reference completeness. These features are not scheduled for implementation in the current release.

---

### AC-12: US-12 — Reader Account Registration

**AC-12.1: Reader registers a new account**
**Given** a visitor is on the registration page,
**When** the visitor fills in username, email, and password fields and submits the form,
**Then** a new reader account is created, a confirmation message is displayed, and the reader is logged in automatically.

**AC-12.2: Registration fails with duplicate username**
**Given** a reader account with username "carfan123" already exists,
**When** a new visitor attempts to register with the same username,
**Then** the form displays an error "用户名已被占用" (Username is already taken).

**AC-12.3: Registration fails with weak password**
**Given** a visitor is on the registration page,
**When** the visitor enters a password shorter than 6 characters,
**Then** the form displays "密码长度不能少于6位" (Password must be at least 6 characters) and registration is blocked.

**Edge Cases**:
- Email already registered: display "该邮箱已被注册" (This email is already registered).
- Form submission with empty required fields: display inline validation errors on each empty field.

---

### AC-13: US-13 — Comment on Articles

**AC-13.1: Authenticated reader posts a comment**
**Given** a logged-in reader is viewing an article detail page,
**When** the reader types a comment into the comment box and clicks "发表评论" (Post Comment),
**Then** the comment appears in the comments section below the article with the reader's username and a timestamp.

**AC-13.2: Empty comment submission is rejected**
**Given** a logged-in reader is viewing an article,
**When** the reader clicks "发表评论" with an empty comment box,
**Then** a validation message "评论内容不能为空" (Comment cannot be empty) is displayed and no comment is posted.

**AC-13.3: Comment displays in chronological order**
**Given** an article has multiple comments,
**When** the comments section is rendered,
**Then** comments are displayed in chronological order (oldest first), with each comment showing username, timestamp, and content.

**Edge Cases**:
- Comment contains script tags: content is sanitized before rendering; scripts are not executed.
- Comment exceeds 1000 characters: display "评论内容不能超过1000字" (Comment cannot exceed 1000 characters) and truncate or block submission.

---

### AC-14: US-14 — Share Article to Social Media

**AC-14.1: Share button opens WeChat share dialog**
**Given** a user is viewing an article detail page,
**When** the user clicks the "分享到微信" (Share to WeChat) button,
**Then** a WeChat share QR code or sharing instructions overlay is displayed.

**AC-14.2: Share button opens Weibo with pre-filled content**
**Given** a user is viewing an article detail page,
**When** the user clicks the "分享到微博" (Share to Weibo) button,
**Then** a new browser tab opens to Weibo's share URL with the article title and URL pre-populated in the share text.

**AC-14.3: Share button copies article link to clipboard**
**Given** a user is viewing an article detail page,
**When** the user clicks the "复制链接" (Copy Link) button,
**Then** the article URL is copied to the system clipboard and a toast message "链接已复制" (Link copied) is displayed.

**Edge Cases**:
- Browser blocks popup for Weibo share: display a fallback message with the share URL for manual copying.
- Clipboard API is not available (older browser): display the URL in a text input for manual copying instead.
