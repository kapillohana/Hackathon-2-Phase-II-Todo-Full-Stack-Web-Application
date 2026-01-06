# Project Constitution

## Core Principles

This project follows strict spec-driven development methodology. All code must be generated from refined specifications - no manual coding is allowed. The development process follows: Spec → Plan → Tasks → Claude Code implementation.

### I. Spec-Driven Development
Specifications must be complete and precise before any implementation begins. All code generation must follow from refined specs, never from ad-hoc implementation. Changes to functionality must go through spec updates first.

### II. Technology Stack Consistency
Use Next.js 16+ with App Router for frontend, FastAPI for backend, SQLModel with Neon Serverless PostgreSQL for database, and Better Auth with JWT for authentication. Maintain consistency across the stack to ensure proper integration.

### III. Multi-User Isolation
All data must be properly isolated by user_id. Authentication and authorization must be enforced at every level. JWT tokens must be verified for all protected endpoints with proper error handling.

### IV. Test-First Implementation
All features must be specified with acceptance criteria and test scenarios before implementation. Code must be testable and include appropriate unit and integration tests.

### V. Clean Code Standards
Maintain high code quality with full type hints, comprehensive error handling, responsive UI design, and clean, maintainable code structure. Follow established patterns and conventions.

### VI. Phase Integration
Successfully integrate Phase 1 in-memory logic into the backend while maintaining the same functionality in a persistent, authenticated system.

## Architecture Constraints

- Frontend and backend must be in separate directories (monorepo structure)
- Database schema must support multi-user isolation
- Authentication must be handled consistently across the application
- API endpoints must follow REST conventions
- Error responses must be consistent and informative

## Security Requirements

- All API endpoints require JWT authentication
- Verify JWT signature with BETTER_AUTH_SECRET
- Return 401 Unauthorized for invalid tokens
- Secure data handling and protection
- Proper secrets management

## Development Process

1. **Specification**: All features must be fully specified before implementation
2. **Planning**: Architectural decisions documented in ADRs when significant
3. **Task Generation**: Break down features into testable, implementable tasks
4. **Implementation**: Claude Code generates code from tasks only
5. **Validation**: All implementations must match specifications exactly

## Feature Requirements

### Basic Task Management (Level 5)
1. **Add Tasks**: Create new tasks with title and description
2. **View Tasks**: Display all tasks for the authenticated user
3. **Update Tasks**: Modify task details including title, description, and completion status
4. **Delete Tasks**: Remove tasks from the system
5. **Mark Complete**: Toggle task completion status

### Multi-User Support
- User isolation via user_id in all task records
- JWT verification for all authenticated endpoints
- Proper authentication and authorization flows

## Code Quality Standards

- Full type hints across the codebase
- Comprehensive error handling
- Responsive UI design
- Clean, maintainable code structure
- Proper documentation and comments where necessary

## Deployment Considerations

- Neon Serverless PostgreSQL for database
- Support for containerized deployment
- Environment-based configuration
- Proper secrets management

## Governance

This constitution supersedes all other practices and development guidelines. All implementations must comply with these principles. Any changes to the constitution require explicit approval and proper documentation.

**Version**: 1.0.0 | **Ratified**: 2026-01-07 | **Last Amended**: 2026-01-07
