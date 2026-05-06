# 🗺️ Roadmap

This roadmap reflects OpenShelf's development phases. Completed phases are locked; upcoming phases are subject to change.

---

## ✅ Completed

### Phase 1 — Project Setup
- Monorepo structure with frontend + backend
- Docker Compose for PostgreSQL and MinIO
- Prisma schema baseline
- ESLint, Prettier, Git hooks

### Phase 2 — Authentication
- User registration and login
- JWT access + refresh token flow
- Protected route middleware
- Zustand auth store (hydration-safe)

### Phase 3 — Resource Management
- Book/document upload with file validation
- Image compression via `sharp`
- PDF compression via `ghostscript`
- MinIO integration with Cloudflare R2 abstraction
- Download and streaming endpoints

### Phase 4 — Social Features
- User profiles with public pages
- Reading lists (create, manage, share)
- Reading clubs (group-based, with membership)

### Phase 5 — Search
- PostgreSQL full-text search with `tsvector` / `tsquery`
- Search across titles, authors, descriptions
- Ranked results with relevance scoring

---

## 🔜 Planned

### Phase 6 — _(To be decided)_
> Open for discussion — [[share your ideas in Discussions](https://github.com/ayomalbanneka/openshelf/discussions/categories/ideas)](https://github.com/ayomalbanneka/openshelf/discussions/categories/ideas)

Candidates under consideration:
- Reading progress tracking
- Book recommendations / related titles
- Admin dashboard for content moderation
- Email notifications
- OAuth (Google, GitHub)
- API rate limiting and abuse protection
- Self-hosting documentation and Docker image on GHCR

---

## 💡 Suggest a Feature

Have an idea for a future phase? Open a thread in the [[💡 Ideas](https://github.com/ayomalbanneka/openshelf/discussions/categories/ideas)](https://github.com/ayomalbanneka/openshelf/discussions/categories/ideas) discussion category.