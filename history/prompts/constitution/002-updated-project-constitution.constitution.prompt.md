---
id: 002
title: updated-project-constitution
stage: constitution
date: 2026-01-19
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: user
command: sp.constitution
labels: ["governance", "phase-ii", "requirements"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - C:\Users\Hp\Desktop\Hackathon-2 Phase-II\.specify\memory\constitution.md
tests:
 - none
---

## Prompt

/sp.constitution

Project: Todo Full-Stack Web Application – Phase II

Core principles:
- Accuracy & completeness: All features must match the 5 Basic Level functionality requirements.
- Security-first: JWT-based authentication ensures user isolation and stateless sessions.
- Scalability: Frontend, backend, and database must be modular and maintainable.
- Clarity & maintainability: All code and architecture should follow best practices for readability, testing, and performance.
- Spec-driven development: Implementation strictly follows Spec-Kit Plus workflow; no manual coding.

Key standards:
- Frontend must use Next.js 16+ with App Router and responsive UI design.
- Backend must use Python FastAPI with RESTful endpoints.
- ORM must be SQLModel; database must be Neon Serverless PostgreSQL.
- Authentication must be implemented via Better Auth with JWT tokens.
- API endpoints must enforce task ownership and return appropriate HTTP status codes.
- All components (frontend, backend, database) must be integrated and tested for user isolation.
- Security: JWT tokens must be validated using shared secret from `BETTER_AUTH_SECRET`.
- Documentation must include API behavior, endpoint definitions, and auth flow.

Constraints:
- No manual coding; all implementation via Claude Code + Spec-Kit Plus.
- JWT tokens expire automatically (configurable, e.g., 7 days).
- Frontend must attach JWT token in `Authorization: Bearer <token>` header for all API calls.
- Backend must filter tasks by authenticated user ID; 401 Unauthorized for invalid/missing tokens.
- Database schema must support task ownership, completion status, and persistent storage.

Success criteria:
- All 5 Basic Level features implemented and functional.
- RESTful API endpoints fully working with JWT-based authentication.
- Responsive frontend interface operational and correctly integrated with backend.
- Data stored correctly in Neon Serverless PostgreSQL and isolated per user.
- Security enforced: users can only view/modify their own tasks, stateless auth verifi

## Response snapshot

Updated the Constitution to v1.1.0 with Phase II requirements.

**Key Changes:**
- **Principles:** Added Security-First, Scalability, and Spec-Driven Development mandates.
- **Tech Stack:** Explicitly defined Next.js 16+, FastAPI, SQLModel, Neon Postgres, Better Auth (JWT).
- **Workflow:** Enforced Agentic Dev Stack (Spec → Plan → Tasks → Implement).
- **Governance:** Established versioning and amendment policies.

**Follow-up:**
- Ensure future feature specs reference these new standards.
- Manually check that specific agent configurations (in `CLAUDE.md`) align with these constitutional mandates.

## Outcome

- ✅ Impact: Project governance aligned with Phase II requirements.
- 🧪 Tests: Templates validated for compatibility (Plan, Spec, Tasks).
- 📁 Files: Content of `.specify/memory/constitution.md` completely replaced with specific project rules.
- 🔁 Next prompts: Proceed to defining the first feature spec.
- 🧠 Reflection: The transition from a generic template to a specific, detailed constitution for a full-stack web app was smooth. The prompt provided comprehensive details that mapped well to the template sections.

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): None
- Next experiment (smallest change to try): None
