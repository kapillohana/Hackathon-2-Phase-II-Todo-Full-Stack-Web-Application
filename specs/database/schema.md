# Database Schema Specification

## Overview

The database schema uses SQLModel (SQLAlchemy + Pydantic) with Neon Serverless PostgreSQL as the backend. The schema supports multi-user isolation with proper relationships and constraints to ensure data integrity.

## Database Configuration

### Connection Settings
- **Database**: Neon Serverless PostgreSQL
- **Connection Pool**: Configured for optimal performance
- **SSL Mode**: Required for production environments
- **Timezone**: UTC for all timestamp fields

### Environment Variables
- `DATABASE_URL`: PostgreSQL connection string with credentials
- `NEON_POOL_MIN`: Minimum connection pool size (default: 1)
- `NEON_POOL_MAX`: Maximum connection pool size (default: 10)

## Core Data Models

### User Model
**Table Name**: `users`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | Primary Key, Not Null, Default: gen_random_uuid() | Unique user identifier |
| email | VARCHAR(255) | Not Null, Unique, Index | User's email address |
| name | VARCHAR(100) | Nullable | User's display name |
| password_hash | VARCHAR(255) | Not Null | BCrypt hash of user's password |
| is_active | BOOLEAN | Not Null, Default: true | Account status |
| created_at | TIMESTAMP | Not Null, Default: now() | Account creation timestamp |
| updated_at | TIMESTAMP | Not Null, Default: now() | Last update timestamp |

**Indexes**:
- `idx_users_email`: Unique index on email for fast lookups
- `idx_users_created_at`: Index on creation timestamp for sorting

**Constraints**:
- `users_email_key`: Email must be unique across all users
- `users_email_check`: Email format validation (application level)

### Task Model
**Table Name**: `tasks`

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | Primary Key, Not Null, Default: gen_random_uuid() | Unique task identifier |
| user_id | UUID | Not Null, Foreign Key | Reference to owning user |
| title | VARCHAR(255) | Not Null | Task title |
| description | TEXT | Nullable | Task description (up to 1000 chars) |
| completed | BOOLEAN | Not Null, Default: false | Completion status |
| created_at | TIMESTAMP | Not Null, Default: now() | Task creation timestamp |
| updated_at | TIMESTAMP | Not Null, Default: now() | Last update timestamp |

**Indexes**:
- `idx_tasks_user_id`: Index on user_id for efficient user filtering
- `idx_tasks_completed`: Index on completion status for filtering
- `idx_tasks_created_at`: Index on creation timestamp for sorting
- `idx_tasks_user_completed`: Composite index for user and completion status

**Foreign Key Constraints**:
- `tasks_user_id_fkey`: References users(id) with CASCADE delete
  - When user is deleted, all their tasks are automatically deleted
  - Prevents orphaned tasks in the database

**Check Constraints**:
- `tasks_title_check`: Title length between 1 and 255 characters
- `tasks_description_check`: Description length up to 1000 characters

## Relationship Mapping

### User → Tasks (One-to-Many)
- One user can have many tasks
- Tasks are automatically filtered by user_id for isolation
- CASCADE delete ensures data consistency

**SQLModel Relationship**:
```python
class User(SQLModel, table=True):
    id: UUID = Field(default_factory=uuid4, primary_key=True)
    # ... other fields
    tasks: List["Task"] = Relationship(back_populates="user")

class Task(SQLModel, table=True):
    id: UUID = Field(default_factory=uuid4, primary_key=True)
    user_id: UUID = Field(foreign_key="users.id", ondelete="CASCADE")
    # ... other fields
    user: User = Relationship(back_populates="tasks")
```

## Indexing Strategy

### Primary Indexes
- Primary keys are automatically indexed
- UUID fields have efficient indexing for lookups

### Query-Optimized Indexes
1. **User Lookup**: `users.email` - for authentication queries
2. **Task Filtering**: `tasks.user_id` - for user isolation
3. **Task Status**: `tasks.completed` - for completion filtering
4. **Task Sorting**: `tasks.created_at` - for chronological ordering
5. **Composite Queries**: `(user_id, completed)` - for common user/status queries

### Performance Considerations
- Indexes balance query performance with write performance
- Monitor index usage and remove unused indexes
- Consider partial indexes for frequently queried subsets

## Data Validation

### Application-Level Validation
- Email format validation using regex patterns
- Password strength requirements
- Title length constraints (1-255 chars)
- Description length constraints (0-1000 chars)

### Database-Level Constraints
- NOT NULL constraints for required fields
- UNIQUE constraints for email addresses
- Foreign key constraints for referential integrity
- CHECK constraints for data format validation

## Migration Strategy

### Initial Schema Creation
1. Create `users` table with all required fields
2. Create `tasks` table with foreign key relationship
3. Create all required indexes
4. Set up proper constraints

### Future Migration Considerations
- Use Alembic for database migrations
- Maintain backward compatibility during schema changes
- Plan for zero-downtime deployments
- Backup strategy for migration safety

## Security Considerations

### Data Isolation
- All queries must filter by user_id to prevent unauthorized access
- Foreign key constraints ensure referential integrity
- CASCADE delete prevents orphaned records

### Sensitive Data
- Passwords stored as BCrypt hashes only
- No plain text passwords in database
- Consider encryption for sensitive fields if needed

### Access Control
- Database user has minimal required permissions
- No direct database access from frontend
- All database access through backend API

## Performance Optimization

### Query Optimization
- Use indexes for common query patterns
- Limit result sets with pagination
- Use efficient JOIN operations
- Consider read replicas for read-heavy operations

### Connection Management
- Use connection pooling to optimize database connections
- Implement proper connection timeout handling
- Monitor connection usage and adjust pool sizes

## Backup and Recovery

### Backup Strategy
- Automated daily backups of PostgreSQL database
- Point-in-time recovery capability
- Off-site backup storage for disaster recovery

### Recovery Procedures
- Documented procedures for database restoration
- Regular backup verification
- Test recovery procedures periodically

## Monitoring and Maintenance

### Database Health
- Monitor query performance and slow queries
- Track database size and growth
- Monitor connection pool usage
- Log database errors and anomalies

### Maintenance Tasks
- Regular index optimization
- Query plan analysis
- Database statistics updates
- Archive old or unused data when applicable

## Schema Evolution

### Adding New Fields
- Use proper migration scripts
- Consider backward compatibility
- Plan for data migration if needed
- Update all relevant code and tests

### Removing Fields
- Deprecate fields before removal
- Ensure no code depends on field
- Plan data migration or archival
- Use proper migration procedures

### Modifying Constraints
- Carefully consider impact on existing data
- Plan migration for constraint changes
- Test constraint changes thoroughly
- Update validation logic in application code