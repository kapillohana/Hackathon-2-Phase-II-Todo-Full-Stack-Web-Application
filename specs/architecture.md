# Architecture Specification

## High-Level Architecture

The Todo Full-Stack Web Application follows a modern three-tier architecture pattern with clear separation of concerns between the frontend, backend, and database layers.

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────────┐
│   Frontend      │    │    Backend       │    │     Database        │
│   (Next.js)     │◄──►│   (FastAPI)      │◄──►│  (Neon PostgreSQL)  │
│                 │    │                  │    │                     │
│ - React UI      │    │ - REST API       │    │ - SQLModel Schema  │
│ - App Router    │    │ - JWT Auth       │    │ - User isolation   │
│ - API calls     │    │ - Business Logic │    │ - ACID transactions│
└─────────────────┘    └──────────────────┘    └─────────────────────┘
```

## Component Breakdown

### Frontend Layer (Next.js 16+)

#### Technology Stack
- **Framework**: Next.js 16+ with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS or similar modern CSS framework
- **State Management**: React hooks and context API

#### Key Components
- **Authentication Pages**: Login, register, and password recovery
- **Task Management Pages**: Dashboard, task list, task creation/editing
- **Layout Components**: Navigation, headers, footers
- **UI Components**: Forms, buttons, modals, task cards
- **API Integration**: Client-side API calls with proper error handling

#### Routing Structure
```
/
├── /login          # Authentication page
├── /register       # User registration
├── /dashboard      # Main task management interface
├── /tasks          # Task list view
├── /tasks/[id]     # Individual task view/edit
└── /api/auth/...   # Authentication API routes
```

### Backend Layer (FastAPI)

#### Technology Stack
- **Framework**: FastAPI with Pydantic for data validation
- **Language**: Python 3.9+
- **Database ORM**: SQLModel for database interactions
- **Authentication**: Better Auth with JWT

#### API Endpoints
```
/api/
├── /auth/          # Authentication endpoints
│   ├── POST /login
│   ├── POST /register
│   └── POST /logout
├── /tasks/         # Task management endpoints
│   ├── GET /       # Get user's tasks
│   ├── POST /      # Create new task
│   ├── GET /{id}   # Get specific task
│   ├── PUT /{id}   # Update task
│   └── DELETE /{id} # Delete task
└── /users/         # User management endpoints
    └── GET /me     # Get current user info
```

#### Core Services
- **Authentication Service**: JWT token generation and validation
- **Task Service**: Business logic for task operations
- **User Service**: User management and validation
- **Database Service**: SQLModel-based data access layer

### Database Layer (Neon Serverless PostgreSQL)

#### Schema Design
- **users table**: User account information
- **tasks table**: Task records with user_id foreign key
- **indexes**: Optimized for common query patterns
- **constraints**: Data integrity and validation rules

#### Data Models
- **User Model**: Authentication data, user preferences
- **Task Model**: Title, description, completion status, user relationship
- **Relationships**: Proper foreign key constraints and cascading rules

## Authentication Flow

### JWT-Based Authentication
1. User authenticates via login endpoint
2. Backend generates JWT with user claims
3. Token returned to frontend and stored securely
4. Subsequent requests include Authorization header
5. Backend validates JWT signature using BETTER_AUTH_SECRET
6. User context extracted from token for authorization

### Security Measures
- JWT tokens with proper expiration times
- Secure token storage (httpOnly cookies or secure local storage)
- Rate limiting on authentication endpoints
- Input validation and sanitization
- SQL injection prevention through ORM usage

## Data Flow Patterns

### Task Creation Flow
```
Frontend → API Request → Authentication Check → Business Logic → Database → Response
```

### Task Retrieval Flow
```
Frontend → API Request → Authentication Check → Authorization Check → Database Query → Response
```

### Error Handling Flow
```
Error → Logging → User-Friendly Message → Frontend Display
```

## Deployment Architecture

### Containerization
- Docker containers for frontend and backend
- Environment-based configuration
- Secrets management through environment variables

### Infrastructure Components
- **Frontend Container**: Next.js application server
- **Backend Container**: FastAPI application server
- **Database**: Neon Serverless PostgreSQL instance
- **Load Balancer**: Traffic distribution and SSL termination
- **CDN**: Static asset delivery optimization

## Performance Considerations

### Frontend Optimization
- Code splitting and lazy loading
- Image optimization and compression
- Caching strategies for API responses
- Responsive design for various screen sizes

### Backend Optimization
- Database query optimization with proper indexing
- Connection pooling for database operations
- Caching for frequently accessed data
- Rate limiting to prevent abuse

### Database Optimization
- Proper indexing strategy for common queries
- Connection pooling and efficient query patterns
- Regular maintenance and monitoring
- Backup and recovery procedures

## Security Architecture

### Authentication Security
- Strong password policies
- Secure JWT generation with proper secrets
- Token expiration and refresh mechanisms
- Secure transmission over HTTPS

### Authorization Security
- Role-based access control (RBAC)
- User isolation through user_id filtering
- Input validation and sanitization
- Protection against common web vulnerabilities

### Data Security
- Encryption at rest for sensitive data
- Secure API endpoint design
- Proper error message handling to avoid information leakage
- Audit logging for security events

## Monitoring and Observability

### Logging Strategy
- Structured logging with appropriate levels
- Request/response logging for debugging
- Error tracking and alerting
- Performance metrics collection

### Health Checks
- Application health endpoints
- Database connectivity monitoring
- External service dependency checks
- Automated alerting for failures