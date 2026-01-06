# Claude Code Instructions

## Project Overview

This is the root directory for the Todo Full-Stack Web Application. This monorepo contains both frontend and backend components with a spec-driven development approach.

## Claude Code Guidelines

### General Rules
- Follow spec-driven development methodology
- All code must be generated from specifications in `specs/` folder
- Maintain consistency with the project constitution in `.specify/memory/constitution.md`
- Use Next.js 16+ with App Router for frontend
- Use FastAPI for backend services
- Use SQLModel with Neon Serverless PostgreSQL for database
- Use Better Auth with JWT for authentication

### File Organization
- Frontend code in `frontend/` directory
- Backend code in `backend/` directory
- Specifications in `specs/` directory
- Configuration in root and appropriate subdirectories

### Development Workflow
1. Review specifications in `specs/` before implementing features
2. Follow the architecture defined in `specs/architecture.md`
3. Implement features according to API contracts in `specs/api/rest-endpoints.md`
4. Use database schema from `specs/database/schema.md`
5. Follow UI component specifications in `specs/ui/components.md`

### Code Quality
- Use type hints throughout the codebase
- Implement comprehensive error handling
- Follow security best practices
- Write clean, maintainable code
- Follow responsive design principles

### Integration Points
- Phase 1 in-memory logic should be integrated into backend
- Frontend and backend must communicate via defined API contracts
- Authentication must be consistent across all components
- Database interactions must follow SQLModel patterns

## Directory Structure Reference
- `.specify/` - Spec-Kit Plus configuration and memory
- `specs/` - All project specifications
- `frontend/` - Next.js application
- `backend/` - FastAPI application
- `docker-compose.yml` - Container orchestration
- `README.md` - Project setup and usage instructions