<!--
Sync Impact Report: v1.0.0 → v1.1.0
- Modified Principles: All principles updated to match Phase II requirements.
- Added Sections: Security Requirements, Technology Stack, Governance.
- Version: Bumped to 1.1.0 (Minor) due to major scope expansion (Phase II) and adding new principles.
- Templates Validated:
  - .specify/templates/plan-template.md: ✅ Compatible
  - .specify/templates/spec-template.md: ✅ Compatible
  - .specify/templates/tasks-template.md: ✅ Compatible
- Follow-up: Ensure all future specs reference the new tech stack (Next.js 16+, FastAPI, etc.).
-->
# Todo Full-Stack Web Application – Phase II Constitution

## Core Principles

### I. Accuracy & Completeness
All features must match the 5 Basic Level functionality requirements. No partial implementations; every feature must be fully working as per the specification.

### II. Security-First
JWT-based authentication ensures user isolation and stateless sessions. All API endpoints must be protected, and data access must be scoped to the authenticated user. Secrets must be managed securely (e.g., `BETTER_AUTH_SECRET`).

### III. Scalability
Frontend, backend, and database must be modular and maintainable. The architecture should support future growth without requiring significant refactoring.

### IV. Clarity & Maintainability
All code and architecture should follow best practices for readability, testing, and performance. Code must be self-documenting where possible, with clear separation of concerns.

### V. Spec-Driven Development (NON-NEGOTIABLE)
Implementation strictly follows Spec-Kit Plus workflow; no manual coding. All work begins with a spec, followed by a plan, then tasks, and finally implementation via Claude Code agents.

## Technology Standards (Phase II)

### Frontend
- **Framework**: Next.js 16+ (App Router)
- **UI**: Responsive design, mobile-friendly.
- **Auth Integration**: Attach JWT token in `Authorization: Bearer <token>` header.

### Backend
- **Framework**: Python FastAPI
- **API Style**: RESTful endpoints with appropriate HTTP status codes.
- **Auth Validation**: Verify JWT signature using shared secret; enforce task ownership.

### Database
- **Engine**: Neon Serverless PostgreSQL
- **ORM**: SQLModel
- **Schema**: Must support task ownership, completion status, and persistent storage.

### Authentication
- **Provider**: Better Auth with JWT tokens.
- **Token**: Self-contained credentials with user info; auto-expiry (e.g., 7 days).
- **Flow**: Frontend login → JWT → API requests → Backend verification.

## Development Workflow

### Agentic Dev Stack
1.  **Write Spec**: Define features and user stories.
2.  **Generate Plan**: Architect the solution.
3.  **Break into Tasks**: Create actionable steps.
4.  **Implement**: Use specialized agents (Frontend, Backend, DB, Auth) to execute tasks.

### Code Quality Gates
- **Tests**: All endpoints must have associated tests (though manual coding is disallowed, agents should generate tests).
- **Linting**: Code must be linted and formatted according to language standards (PEP8 for Python, Prettier/ESLint for JS/TS).
- **Review**: All artifacts (spec, plan, code) are subject to review against this constitution.

## Governance

### Supremacy
This Constitution supersedes all other project documents. In case of conflict, this document prevails.

### Amendments
Amendments require a clear reason (e.g., new phase requirements) and must follow the versioning policy below. Interactive confirmation is required for all changes.

### Versioning
- **Major**: Fundamental change in project direction or principles.
- **Minor**: New phase requirements or significant additions to principles.
- **Patch**: Clarifications or minor adjustments.

**Version**: 1.1.0 | **Ratified**: 2026-01-19 | **Last Amended**: 2026-01-19
