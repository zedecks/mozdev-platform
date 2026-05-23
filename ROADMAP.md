# Public Roadmap — mozdev-platform

This document outlines the development phases, ecosystem goals, and future directions for the **mozdev-platform**. As a community-driven initiative, this roadmap is transparent and open to feedback and suggestions.

---

## 🗺️ Development Phases

### 📍 Phase 1: Foundation & MVP (Minimum Viable Product)
*Goal: Establish a solid, performant core system for user onboarding and basic profiles.*

- [ ] **Repository Setup**: Initial monorepo configuration with pnpm workspaces, basic GitHub templates, and documentation (In Progress).
- [ ] **Core Laravel API**:
    - User registration and authentication (JWT or Laravel Sanctum).
    - Database schemas for users, profiles, and initial activity tables.
    - Setup of Laravel Reverb websocket server for realtime communication.
- [ ] **Developer Profiles**:
    - Dynamic profile page showing skills, biography, portfolio links, and status.
    - Core UI component styling based on our Neon Dark Mode design system.
- [ ] **Search Engine Core**: Meilisearch integration to allow instant lookup of users and skills.

---

### 📍 Phase 2: Community Showcase & Collaboration
*Goal: Enable builders to showcase their creations and foster public developer discussions.*

- [ ] **Project Showcases**:
    - Space for builders, startups, and students to upload their projects (with images, description, tags, and repository links).
    - Liking, commenting, and bookmarking mechanics.
- [ ] **Community Forums**:
    - Topic-based developer discussions (General, Backend, Frontend, DevOps, Startups, Jobs).
    - Live updates in forum feeds via Reverb websockets.
- [ ] **Meilisearch Optimization**: Custom relevance tuning to quickly find projects, ideas, and discussions.

---

### 📍 Phase 3: Networking, Jobs & Mentorship
*Goal: Connect talent with opportunities, and facilitate growth through learning.*

- [ ] **Mentorship Matchmaker**:
    - Systems to mark yourself as "Open to Mentor" or "Looking for Mentorship" with specific focus areas.
    - Structured requesting and session booking workspace.
- [ ] **Job Board / Gig Hub**:
    - Mozambique/Africa local remote gig and contract job directory.
    - Direct recruiter-to-developer messaging channel.
- [ ] **GitHub Integration**:
    - Link developer profiles with real GitHub metrics (public contributions, open-source repositories).
    - Pull Request status integration to highlight active project contributors.

---

### 📍 Phase 4: AI Integrations, Platform Federation & Scale
*Goal: Leverage smart tools, ensure performance under heavy load, and expand community reach.*

- [ ] **Ecosystem AI Assistant**:
    - AI helper to suggest active projects, match mentors based on skill gaps, and auto-summarize tech forum discussions.
- [ ] **Federated Webhooks & Integrations**:
    - Community bots for Discord, Slack, and Telegram to syndicate platform updates.
- [ ] **Federated Identity**: Sign in with GitHub, Google, or local tech ID providers.
- [ ] **Scalability Upgrades**: DB read-write splitting, Redis caching strategies, and global CDN caching.

---

## 💡 How to Propose Roadmap Changes
Want to see a feature that is not on this list?
1. Open a **Feature Request** issue in our repository.
2. Discuss the design, architecture, and value to the community.
3. Once approved, the item will be added here and labeled under `help wanted` or `good first issue` for contributors to build.
