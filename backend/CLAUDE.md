# Backend Claude Code Instructions

## Backend Overview

This directory contains the FastAPI backend application for the Todo Full-Stack Web Application. The backend provides RESTful API services, handles authentication, and manages database interactions.

## Technology Stack

- **Framework**: FastAPI with Pydantic for data validation
- **Language**: Python 3.9+
- **Database ORM**: SQLModel (SQLAlchemy + Pydantic)
- **Authentication**: Better Auth with JWT
- **Database**: Neon Serverless PostgreSQL

## Backend Architecture

### Directory Structure
```
backend/
├── app/                    # Main application package
│   ├── __init__.py        # Application factory
│   ├── main.py            # FastAPI app instance
│   ├── api/               # API routes
│   │   ├── __init__.py
│   │   ├── deps.py        # Dependency injection
│   │   ├── auth.py        # Authentication routes
│   │   └── tasks.py       # Task management routes
│   ├── models/            # Data models
│   │   ├── __init__.py
│   │   ├── user.py        # User model
│   │   └── task.py        # Task model
│   ├── schemas/           # Pydantic schemas
│   │   ├── __init__.py
│   │   ├── user.py        # User schemas
│   │   └── task.py        # Task schemas
│   ├── services/          # Business logic
│   │   ├── __init__.py
│   │   ├── auth.py        # Authentication services
│   │   └── tasks.py       # Task services
│   ├── database/          # Database configuration
│   │   ├── __init__.py
│   │   └── session.py     # Database session management
│   └── core/              # Core configurations
│       ├── __init__.py
│       ├── config.py      # Configuration settings
│       └── security.py    # Security utilities
├── tests/                 # Test files
│   ├── __init__.py
│   ├── conftest.py        # Test configuration
│   ├── test_auth.py       # Authentication tests
│   └── test_tasks.py      # Task tests
└── requirements.txt       # Python dependencies
```

## API Development Guidelines

### Route Development
- Follow the API contracts defined in `../specs/api/rest-endpoints.md`
- Use proper HTTP status codes as specified
- Implement consistent error response format
- Include proper request/response validation with Pydantic
- Add comprehensive API documentation with FastAPI

### Authentication Implementation
- Integrate Better Auth for user management
- Validate JWT tokens using BETTER_AUTH_SECRET
- Implement proper user context extraction
- Return 401 Unauthorized for invalid tokens
- Ensure user isolation in all endpoints

## Database Integration

### SQLModel Usage
- Follow the database schema defined in `../specs/database/schema.md`
- Use proper relationships and foreign keys
- Implement proper constraints and indexes
- Use UUID for primary keys
- Implement proper cascade behaviors

### Database Sessions
- Use dependency injection for database sessions
- Implement proper session management and cleanup
- Handle database transactions appropriately
- Use connection pooling for performance

## Data Validation

### Input Validation
- Use Pydantic models for request/response validation
- Implement proper field constraints and validation rules
- Validate user input according to specifications
- Return appropriate error messages for validation failures

### Business Logic Validation
- Implement proper authorization checks
- Validate user permissions for resources
- Check data integrity constraints
- Handle edge cases and error conditions

## Security Implementation

### JWT Authentication
- Generate and validate JWT tokens properly
- Use BETTER_AUTH_SECRET from environment variables
- Implement proper token expiration
- Handle token refresh if needed

### Input Sanitization
- Sanitize all user inputs to prevent injection attacks
- Use parameterized queries through SQLModel
- Validate and sanitize all API inputs
- Implement proper error handling without information leakage

### Rate Limiting
- Implement rate limiting for API endpoints
- Use appropriate limits as specified in API docs
- Handle rate limit exceeded responses properly
- Log and monitor rate limit violations

## Error Handling

### HTTP Error Responses
- Use appropriate HTTP status codes
- Implement consistent error response format
- Provide meaningful error messages
- Log errors appropriately for debugging

### Database Error Handling
- Handle database connection errors
- Manage transaction rollback on failures
- Handle constraint violations appropriately
- Implement proper database session cleanup

## Performance Optimization

### Database Queries
- Use proper indexing strategies
- Optimize queries with proper joins
- Implement pagination for large datasets
- Use eager loading to prevent N+1 queries

### API Performance
- Implement caching for frequently accessed data
- Optimize response times for common operations
- Use proper database connection pooling
- Implement efficient serialization

## Testing Guidelines

### Unit Tests
- Test individual service functions
- Test data validation logic
- Test authentication and authorization logic
- Test error handling scenarios

### Integration Tests
- Test complete API workflows
- Test database interactions
- Test authentication flows
- Test API endpoint contracts

### Test Data Management
- Use test database instances
- Implement proper test data setup and teardown
- Use factories for test data creation
- Isolate test data between test runs

## Configuration Management

### Environment Variables
- Use Pydantic Settings for configuration
- Store sensitive data in environment variables
- Implement proper default values
- Validate required configuration values

### Database Configuration
- Configure connection pooling parameters
- Set proper timeout values
- Implement retry logic for connection failures
- Configure SSL for production environments

## Deployment Considerations

### Production Settings
- Configure proper logging levels
- Set appropriate security headers
- Implement proper CORS settings
- Configure health check endpoints

### Dependencies Management
- Maintain requirements.txt with pinned versions
- Implement proper dependency updates
- Test dependency compatibility
- Use virtual environments for isolation

## Monitoring and Observability

### Logging
- Implement structured logging
- Log important events and errors
- Use appropriate log levels
- Implement request/response logging

### Health Checks
- Implement health check endpoints
- Monitor database connectivity
- Check external service dependencies
- Implement proper alerting mechanisms