# Task CRUD Feature Specification

## Feature Overview

The Task CRUD (Create, Read, Update, Delete) feature enables authenticated users to manage their personal tasks through a web interface. This feature maintains the core functionality from Phase 1 while adding multi-user isolation and persistent storage.

## Functional Requirements

### 1. Create Task (Add)
**Requirement**: Users must be able to create new tasks with title and description
- **Input**: Task title (required), task description (optional), completion status (default: false)
- **Output**: Created task object with unique ID, user_id, title, description, completion status, timestamps
- **Constraints**:
  - Title must be 1-255 characters
  - Description can be up to 1000 characters
  - User must be authenticated
  - Task belongs to authenticated user only
- **Success Criteria**: Task is saved to database and returned to frontend
- **Error Cases**: Invalid input, authentication failure, database error

### 2. Read Tasks (View)
**Requirement**: Users must be able to view all their tasks
- **Input**: Authentication token, optional filters (completed/incomplete, search term)
- **Output**: Array of task objects for the authenticated user
- **Constraints**:
  - Users can only see their own tasks
  - Results should be paginated (default 10 items per page)
  - Results can be sorted by creation date (newest first)
- **Success Criteria**: List of user's tasks returned successfully
- **Error Cases**: Authentication failure, database error

### 3. Update Task
**Requirement**: Users must be able to modify existing tasks
- **Input**: Task ID, updated fields (title, description, completion status)
- **Output**: Updated task object
- **Constraints**:
  - User can only update their own tasks
  - Task ID must exist and belong to user
  - Validation rules apply to updated fields
- **Success Criteria**: Task is updated in database and returned to frontend
- **Error Cases**: Task not found, unauthorized access, invalid input, database error

### 4. Delete Task
**Requirement**: Users must be able to remove tasks from their list
- **Input**: Task ID
- **Output**: Success confirmation
- **Constraints**:
  - User can only delete their own tasks
  - Task ID must exist and belong to user
- **Success Criteria**: Task is removed from database
- **Error Cases**: Task not found, unauthorized access, database error

### 5. Mark Complete/Incomplete
**Requirement**: Users must be able to toggle task completion status
- **Input**: Task ID, completion status (true/false)
- **Output**: Updated task object
- **Constraints**:
  - User can only modify completion status of their own tasks
  - Task ID must exist and belong to user
- **Success Criteria**: Task completion status is updated in database
- **Error Cases**: Task not found, unauthorized access, database error

## User Interface Requirements

### Task List View
- Display all tasks for the authenticated user
- Show task title, description, completion status, and creation date
- Visual indication of completed tasks (strikethrough, checkmark)
- Ability to mark tasks as complete/incomplete with single click
- Pagination controls for large task lists

### Task Creation Form
- Input field for task title (required)
- Textarea for task description (optional)
- Submit button to create task
- Clear validation error messages
- Success feedback after task creation

### Task Edit View
- Form with existing task data pre-filled
- Ability to modify title and description
- Checkbox for completion status
- Save and cancel buttons
- Success/error feedback after update

## API Contract

### Backend Endpoints
```
POST /api/tasks/          # Create new task
GET /api/tasks/           # Get user's tasks with optional filters
GET /api/tasks/{id}       # Get specific task
PUT /api/tasks/{id}       # Update task
DELETE /api/tasks/{id}    # Delete task
```

### Request/Response Formats

**Create Task Request**:
```json
{
  "title": "Task title",
  "description": "Task description (optional)",
  "completed": false
}
```

**Task Response** (all endpoints):
```json
{
  "id": "uuid-string",
  "user_id": "user-uuid",
  "title": "Task title",
  "description": "Task description",
  "completed": false,
  "created_at": "ISO timestamp",
  "updated_at": "ISO timestamp"
}
```

**Get Tasks Response**:
```json
{
  "tasks": [Array of task objects],
  "total": number,
  "page": number,
  "per_page": number
}
```

## Validation Rules

### Input Validation
- **Title**: Required, 1-255 characters, no leading/trailing whitespace
- **Description**: Optional, 0-1000 characters
- **Completion Status**: Boolean (true/false)
- **Task ID**: Valid UUID format, must exist in database

### Business Rules
- Users can only access tasks belonging to their user_id
- Task creation date is automatically set by backend
- Task update date is automatically updated on modifications
- No duplicate validation needed (users can have similar task titles)

## Error Handling

### HTTP Status Codes
- `200 OK`: Successful GET, PUT, PATCH operations
- `201 Created`: Successful POST operation
- `204 No Content`: Successful DELETE operation
- `400 Bad Request`: Invalid input data
- `401 Unauthorized`: Missing or invalid authentication token
- `403 Forbidden`: User trying to access another user's tasks
- `404 Not Found`: Task ID doesn't exist
- `500 Internal Server Error`: Database or server errors

### Error Response Format
```json
{
  "detail": "Human-readable error message",
  "code": "error_code_string"
}
```

## Authentication & Authorization

### Access Control
- All task endpoints require valid JWT authentication
- Users can only access/modify tasks belonging to their user_id
- Backend validates user_id in JWT matches task's user_id
- Unauthorized access attempts return 403 Forbidden

### Security Considerations
- JWT tokens must be validated using BETTER_AUTH_SECRET
- User_id from token must match task's user_id for access
- Input sanitization to prevent injection attacks
- Proper error messages that don't leak system information

## Performance Requirements

### Response Time
- Task creation: < 500ms
- Task retrieval: < 300ms for up to 100 tasks
- Task updates: < 300ms
- Task deletion: < 200ms

### Scalability
- Support for 1000+ tasks per user
- Efficient database queries with proper indexing
- Pagination to handle large result sets

## Testing Requirements

### Unit Tests
- Test all CRUD operations with various input scenarios
- Test validation rules for each field
- Test error handling for invalid inputs
- Test authentication and authorization logic

### Integration Tests
- Test complete API workflows
- Test database interactions
- Test JWT validation and user isolation
- Test pagination and filtering functionality

### Acceptance Tests
- End-to-end user scenarios for all CRUD operations
- Test user isolation (one user can't access another's tasks)
- Test data persistence across application restarts
- Test concurrent access scenarios

## Success Metrics

### Functional
- 100% of CRUD operations work as specified
- Proper user isolation maintained
- All validation rules enforced
- Error handling works correctly

### Performance
- All response times meet requirements
- Database queries are optimized
- Application scales with user base growth

### Security
- Authentication required for all endpoints
- Authorization properly enforced
- No data leakage between users
- Secure token handling implemented