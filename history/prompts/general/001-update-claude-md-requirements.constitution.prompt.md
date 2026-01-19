---
id: 001
title: update-claude-md-requirements
stage: constitution
date: 2026-01-19
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: user
command: task
labels: ["project-setup", "configuration", "requirements"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - C:\Users\Hp\Desktop\Hackathon-2 Phase-II\CLAUDE.md
tests:
 - none
---

## Prompt

update the `claude.md` file based on my project
requirements.
In this file:
-use Auth Agent for authentification
-Use frontened agent for frontend development (e.g Next.js)
-Use DB Agent for database design and operations.
-Use FastAPI Backend Agent for backend development.

below are my project's requirements:

Phase II: Todo Full-Stack Web Application
Basic Level Functionality
Objective: Using Claude Code and Spec-Kit Plus transform the
 console app into a modern multi-user web application with
persistent storage.
💡Development Approach: Use the Agentic Dev Stack workflow:
Write spec → Generate plan → Break into tasks → Implement
via Claude Code. No manual coding allowed. We will review
the process, prompts, and iterations to judge each phase and
 project.
Requirements
Implement all 5 Basic Level features as a web application
Create RESTful API endpoints
Build responsive frontend interface
Store data in Neon Serverless PostgreSQL database
Authentication – Implement user signup/signin using Better
Auth
Technology Stack
Layer
Technology
Frontend
Next.js 16+ (App Router)
Backend
Python FastAPI
ORM
SQLModel
Database
Neon Serverless PostgreSQL
Spec-Driven
Claude Code + Spec-Kit Plus
Authentication
Better Auth



Better Auth can be configured to issue JWT (JSON Web Token)
tokens when users log in. These tokens are self-contained
credentials that include user information and can be
verified by any service that knows the secret key.
How It Works
User logs in on Frontend → Better Auth creates a session and
 issues a JWT token
Frontend makes API call → Includes the JWT token in the
Authorization: Bearer <token> header
Backend receives request → Extracts token from header,
verifies signature using shared secret
Backend identifies user → Decodes token to get user ID,
email, etc. and matches it with the user ID in the URL
Backend filters data → Returns only tasks belonging to that
user

## Response snapshot

I've updated the `CLAUDE.md` file with your project requirements and the specific agent mappings you requested. I've configured:

- **Auth Agent** (`auth-specialist`) for authentication
- **Frontend Agent** (`nextjs-frontend-developer`) for Next.js development
- **DB Agent** (`neon-postgres-agent`) for database operations
- **Backend Agent** (`fastapi-backend-developer`) for FastAPI development

I also added the detailed Phase II requirements, including the tech stack (Next.js 16+, FastAPI, SQLModel, Neon Postgres, Better Auth) and the specific JWT authentication implementation details.

## Outcome

- ✅ Impact: Updated project configuration to align with Phase II requirements and agentic workflow.
- 🧪 Tests: No tests run as this was a documentation update.
- 📁 Files: Modified CLAUDE.md to include new requirements and agent mappings.
- 🔁 Next prompts: Next steps would likely involve creating the spec for the features.
- 🧠 Reflection: The user provided clear mapping instructions for agents which were incorporated directly into the configuration file.

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): None
- Next experiment (smallest change to try): None
