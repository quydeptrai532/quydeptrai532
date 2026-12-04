# Hi, I'm Vi Trung Quý

**Backend Developer (Java / Spring Boot / MySQL)** | **100% Self-Taught Systems Builder (4,750+ Live Mod Downloads)** | Full-Stack (**React / TypeScript**), **DevOps** & **Applied AI**  
IT Student at **PTIT × Rikkei Education** (`2024 – 2026`, `HN-K24-CNTT3`) | **IELTS 6.0** | **972 GitHub contributions** in the last year.

---

### Core Strengths & Systems Mindset

- **Systems Thinking & 100% Self-Learning:** Independently reverse-engineered undocumented game scripts & hook architectures (*Battle Brothers* / Squirrel) with zero mentorship — designing state machines, save-state serialization/migration, cross-module compatibility guards, and maintaining live releases for thousands of real players.
- **Backend & Core Engineering:** Java (17, 21), Spring Boot (3.x), Spring Security (JWT, Refresh Token, RBAC), Spring Data JPA / Hibernate, Spring AOP, RESTful API, OpenAPI/Swagger, C & Data Structures/Algorithms
- **Database & Concurrency:** MySQL 8.x, SQL Schema & Query Optimization, Flyway, Redis, Caffeine Cache, Pessimistic Locking (`SELECT ... FOR UPDATE`), Optimistic Locking (`@Version`), Transactional Rollback
- **Frontend:** React (18, 19), TypeScript, JavaScript, HTML5/CSS3, Tailwind CSS, Ant Design, Redux Toolkit, Axios
- **DevOps, Testing & AI:** Docker & Docker Compose, Nginx, GitHub Actions CI/CD (GHCR), JUnit 5, Mockito, Playwright E2E, Gemini LLM Integration (prompt guard, DB verification, retry/caching)

---

### Independent Production Engineering — Battle Brothers Mods (Nexus Mods • 100% Self-Taught)

Independently researched internal game code/data structures, scripted (Squirrel + Modern Hooks / Modding Script Hooks), debugged, and maintained a 3-mod expansion suite serving live global players (**4,750 total downloads / 3,336 unique / 61 endorsements / 22,228 views** across 3 flagship mods; **5,340 total downloads** including compatibility build):

- **[Fantasy Class Evolution](https://www.nexusmods.com/battlebrothers/mods/1141)** — `1,647 downloads` (`1,223 unique`, `21 endorsements`, `8,582 views`): Rule engine for 15 main classes & 30 specialization paths, combat trials, Mastery I–III, Illustrated Class Codex UI & non-destructive per-character respec serialization.
- **[Fantasy Faction Wars](https://www.nexusmods.com/battlebrothers/mods/1140)** — `1,488 downloads` (`1,086 unique`, `21 endorsements`, `7,785 views`): 4 autonomous hostile factions, Warfront state machine (`Mobilization → Decisive Battle`), 6-role world-map army AI, 5-tier Player Grudge & Command Vacuum mechanics, War Chronicle UI.
- **[Fantasy Bro EndGameHunt](https://www.nexusmods.com/battlebrothers/mods/1138)** — `1,615 downloads` (`1,027 unique`, `19 endorsements`, `5,861 views`): 3 multi-stage hunt chains, 3–5 floor randomized dungeons, HP-threshold boss phase gates, persistent Nemesis ledger UI, World Tiers I–IV & cross-mod save migration.
- **[Unofficial Fantasy Bros 5.0f Compatibility Build](https://www.nexusmods.com/battlebrothers/mods/1139)** — `590 downloads` (`531 unique`): Community compatibility maintenance release.

---

### Featured Backend & Full-Stack Projects

| Project | Highlights & Architecture | Stack |
| :--- | :--- | :--- |
| [**PROJECT-Quan-ly-hoc-phan**](https://github.com/quydeptrai532/PROJECT-Quan-ly-hoc-phan) | Course Registration & Academic Management System (**102 PRs merged**). Pessimistic locking for seat capacity, prerequisite cycle detection, grade state machine, QR PDF transcripts, Gemini chatbot, 23/23 backend unit tests + Playwright E2E + GHCR CI/CD. | Java 21, Spring Boot 3.4, MySQL 8.4, React 18, JWT, Docker |
| [**Project-Holiday-HotelCRM**](https://github.com/quydeptrai532/Project-Holiday-HotelCRM) | **NexaCRM** — Multi-tenant SaaS Hotel CRM (**150 Java classes, 34 test cases**). Tenant isolation via `ThreadLocal` + Hibernate `@Filter`, dual security chain (JWT + CSRF), PayOS billing webhook, optimistic + pessimistic room booking locks. | Java 21, Spring Boot 3.5, MySQL, Flyway, Thymeleaf, Docker |
| [**CNTT3_AppliedAI_DanhGiaNangLuc**](https://github.com/quydeptrai532/CNTT3_AppliedAI_DanhGiaNangLuc) | HelpDesk + **AI Ticket Triage API** (`/api/ai/triage`) integrating Gemini (`gemini-2.5-flash`) with prompt-injection guard, DB anti-hallucination verification, 10-min cache, `429` retry & **17/17 tests passing**. | Java 17, Spring Boot 3.3, Gemini API, JUnit 5 |
| [**HN-K24-CNTT3_DB_BE_DanhGiaNangLuc**](https://github.com/quydeptrai532/HN-K24-CNTT3_DB_BE_DanhGiaNangLuc) | **CinemaBox** — Concurrency-safe booking engine using `@Lock(PESSIMISTIC_WRITE)`, `CHECK (available_seats >= 0)`, payment failure rollback (`402`), analytical SQL queries & multi-threaded `BookingApiTest`. | Java 17, Spring Boot 3.3, JPA, SQL |
| [**Project_Rikkei_Bank_CNTT3_ViTrungQuy**](https://github.com/quydeptrai532/Project_Rikkei_Bank_CNTT3_ViTrungQuy) | Digital Banking REST API with JWT refresh tokens, Redis, Cloudinary eKYC upload, Spring AOP audit logging & controller/service unit tests. | Java 17, Spring Boot 3.5, MySQL, Redis, AOP |
| [**devops-final-de006-vitrungquy**](https://github.com/quydeptrai532/devops-final-de006-vitrungquy) | Containerized Student Management Service with multi-stage Docker build, MySQL 8 healthcheck, Nginx reverse proxy & GitHub Actions CI/CD deploy. | Docker, Nginx, GitHub Actions, Spring Boot, MySQL 8 |

---

### Connect
- **Email:** 123eobitten@gmail.com
- **Location:** Hanoi, Vietnam
- **All Mods:** [Nexus Mods Author Page](https://www.nexusmods.com/games/battlebrothers/mods?author=quydeptrai)
