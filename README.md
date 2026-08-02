# Campus Ops Platform
 
An AI-powered campus operations platform for students — attendance tracking, resource booking, AI-assisted doubt-solving over course material (RAG), and event coordination, all in one place.
 
## Features
 
- **Attendance** — track and manage attendance records
- **Resource Booking** — book rooms, labs, and equipment with conflict detection
- **Doubt Solving (RAG)** — ask questions over course material and get grounded answers
- **Event Coordination** — create, RSVP, and get notified about campus events
## Tech Stack
 
- **Backend:** FastAPI (Python), PostgreSQL, pgvector
- **Frontend:** Next.js (React)
- **Auth:** JWT, role-based access (student / faculty / admin)
- **AI/RAG:** LLM API + embeddings over course material
## Project Structure
 
```
backend/    FastAPI app, DB models, API routes, RAG pipeline
frontend/   Next.js app, dashboards, chat UI
docs/       Architecture diagrams, API contract, meeting notes
```
 
## Team
 
| Name | Owns |
|---|---|
| _TBD_ | Backend & Auth |
| _TBD_ | RAG / LLM Pipeline |
| _TBD_ | Events Module |
| _TBD_ | Frontend / UX |
| _TBD_ | DevOps / Integration / QA |
 
## Getting Started
 
Setup instructions will be added here once `backend/` and `frontend/` are scaffolded.
 
## Contributing
 
See [CONTRIBUTING.md](./CONTRIBUTING.md) for our git workflow and branching rules before opening a PR
