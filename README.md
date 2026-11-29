# D'ArTruss — Blog & Photography Platform

## Project overview
A personal publishing website for a future freelance business, combining articles and knowledge-sharing with a curated photography gallery. The website is intended to become the central hub for the author's work and link to publications and photography hosted on external platforms.

## Objectives
- Build a full-stack web application from scratch.
- Learn and apply client-side and server-side web development.
- Implement database-backed content and CRUD operations.
- Practice routing, templating, validation, security, testing, and version control.
- Develop a polished, responsive site that can later be deployed to `dartruss.nl`.

## Planned features

### Core
- Blog/article overview with published articles
- Individual article pages
- Admin login and logout
- Admin create, edit, and delete article functionality
- Persistent data stored in SQLite
- Responsive design for desktop and mobile
- Server-side validation and basic security protections
- At least one JavaScript/AJAX feature (planned: load more articles or filtering)

### Additional features
- About page
- Curated photography gallery using selected personal photographs
- External links to publications and platforms such as Medium, Instagram, Unsplash, and other sites 
- Flexible article tags to help readers discover related content and filter the article list by subject
- Optional enhancements, considered after the core features are complete: search, categories/tags, gallery lightbox, or Vue.js for a specific interactive component if it has a clear purpose

## Planned technology stack
- **Frontend:** HTML, CSS, JavaScript; Bootstrap may be used selectively for responsive layout
- **Backend:** Node.js, Express
- **Server-side templates:** EJS
- **Database:** SQLite, SQL
- **Version control:** Git, GitHub

## Architecture (planned)
1. Browser requests a page or submits a form.
2. Express receives the request and runs the relevant route and validation.
3. Server-side code reads from or writes to SQLite using SQL.
4. Express passes retrieved data to an EJS template.
5. The server returns generated HTML to the browser.
6. JavaScript/AJAX will support selected dynamic interactions without requiring a full page reload.

## Scope decisions
- Single-author content model.
- No visitor registration or multiple roles in the initial version.
- Admin-only article management.
- Articles may have multiple tags rather than being restricted to predefined categories, allowing flexible content organization.
- Tags will help readers discover related articles and may be used to filter the article overview.
- External platform links are included; automated social-media integrations and API synchronization are not planned.
- Photography is a curated gallery; it does not need to be database-driven in the first version.
- React is not planned. Vue.js may be considered later for a focused interactive component or if required by learning objectives.

## Development approach
The project will be developed incrementally, with learning and implementation combined. Each major feature will involve planning, understanding the relevant concepts, implementing, testing, and documenting decisions or changes. Git commits will track meaningful progress.

## Status
**Phase 1 — Conception:** In progress  
**Phase 2 — Development/reflection:** Not started  
**Phase 3 — Finalization:** Not started

## Repository
GitHub repository URL: *https://github.com/T2Russ/D-ArTruss_blog_and_photography_site.git*
