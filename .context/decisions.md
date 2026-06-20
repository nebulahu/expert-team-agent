# Decision Log

> All agents append decisions here when making architectural or design choices.
> Format: [Date] [Agent] Decision — Rationale

---

## [2026-06-20] [product-manager] Decoupled frontend/backend architecture via REST API
- Rationale: The workflow mandates backend-dev produce an OpenAPI 3.0 schema before frontend-dev starts. A decoupled architecture (React SPA frontend, REST API backend) aligns with this contract-first approach and allows parallel development after the API schema is published.

## [2026-06-20] [product-manager] Two primary personas: Car Enthusiast (reader) and Content Editor (admin)
- Rationale: The project brief mentions both "browse and read" (consumer side) and "content management" (admin side). These are distinct user groups with different needs. A Casual Visitor persona is also defined for first-time landing page interactions.

## [2026-06-20] [product-manager] Admin authentication required; readers are unauthenticated
- Rationale: Content management (article CRUD) requires authentication to prevent unauthorized modifications. The project brief does not mention reader accounts or personalization, so anonymous browsing is sufficient for consumers. This keeps MVP scope tight.

## [2026-06-20] [product-manager] Chinese-language content, single-language MVP
- Rationale: The project is described as a "汽车新闻垂类网站" (car news vertical site) targeting a Chinese-speaking audience. Multi-language support is out of scope for the initial release.

## [2026-06-20] [product-manager] Four article categories for MVP
- Rationale: The project brief explicitly lists: new car releases (新车发布), reviews (评测), industry news (行业新闻), and technology (技术). These four categories form the baseline taxonomy. Additional categories can be added in a future iteration.

## [2026-06-20] [product-manager] Pagination over infinite scroll for article lists
- Rationale: Pagination provides clearer navigation, supports SEO-friendly URL structures, and is easier to implement consistently across both the public-facing site and the admin panel. Infinite scroll can be evaluated post-MVP.

## [2026-06-20] [product-manager] Article images stored as URLs, not as uploaded binary assets
- Rationale: The project brief does not specify image upload or asset management. Storing images as external URLs (hosted on a CDN or third-party image service) simplifies the MVP backend and avoids file storage and processing complexity.
