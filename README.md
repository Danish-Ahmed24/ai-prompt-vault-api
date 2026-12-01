# AI Prompt Vault API

A RESTful backend API for discovering, sharing, and organizing AI prompts with social interactions, built with **FastAPI**, **SQLAlchemy**, **MySQL**, and **JWT / Argon2 authentication**.

- **Interactive API Docs (Swagger UI):** https://ai-prompt-vault-api-production-0633.up.railway.app/docs

---

## Features

- **Authentication & Security:** JWT bearer authentication with Argon2 password hashing and resource-level ownership checks.
- **Prompt CRUD:** Create, update, delete, and browse prompts with `public` / `private` visibility controls and pagination.
- **Nested Comments:** Comment threads on prompts with user ownership validation and paginated retrieval.
- **Polymorphic Reactions:** Like/dislike reaction system and aggregated stats across both prompts and comments.

---

## Tech Stack

- **Framework:** FastAPI (Python 3.13) + Pydantic v2
- **Database & ORM:** MySQL 8.0+ & SQLAlchemy
- **Auth:** JWT + Argon2
- **Deployment:** Railway

---

## Quick Test Flow (Swagger UI)

1. **Register** via `POST /register`
2. **Authenticate** via `POST /token` and click **Authorize** with your bearer token
3. **Create a prompt** via `POST /prompts`
4. **Comment & react** via `POST /prompts/{id}/comments` and `POST /reactions`

---

## Roadmap

Tracked in [GitHub Issues](https://github.com/Danish-Ahmed24/ai-prompt-vault-api/issues):
- [ ] **Web Frontend UI:** Build a modern web client for browsing, searching, bookmarking, and sharing prompts on top of this API.
- [ ] **Bookmarks & User Profiles:** Saved prompt collections and public creator profiles.
