# REST API Endpoints Specification

## API Overview

The Todo application provides a RESTful API that follows standard HTTP methods and status codes. All endpoints (except authentication) require JWT authentication in the Authorization header.

### Base URL
- Development: `http://localhost:8000/api/`
- Production: `https://api.todoapp.com/api/`

### Authentication
All protected endpoints require a valid JWT token in the Authorization header:
```
Authorization: Bearer <jwt-token>
```

## Authentication Endpoints

### Register User
- **Endpoint**: `POST /auth/register`
- **Description**: Creates a new user account
- **Authentication**: Not required
- **Request Body**:
  ```json
  {
    "email": "string (required, valid email)",
    "password": "string (required, 8+ chars)",
    "name": "string (optional, 1-100 chars)"
  }
  ```
- **Response**:
  - `201 Created`: User created successfully
    ```json
    {
      "token": "jwt-token",
      "user": {
        "id": "uuid",
        "email": "string",
        "name": "string",
        "created_at": "timestamp"
      }
    }
    ```
  - `400 Bad Request`: Invalid input data
  - `409 Conflict`: Email already exists

### Login User
- **Endpoint**: `POST /auth/login`
- **Description**: Authenticates user and returns JWT token
- **Authentication**: Not required
- **Request Body**:
  ```json
  {
    "email": "string (required)",
    "password": "string (required)"
  }
  ```
- **Response**:
  - `200 OK`: Login successful
    ```json
    {
      "token": "jwt-token",
      "user": {
        "id": "uuid",
        "email": "string",
        "name": "string",
        "created_at": "timestamp"
      }
    }
    ```
  - `400 Bad Request`: Invalid input format
  - `401 Unauthorized`: Invalid credentials

### Logout User
- **Endpoint**: `POST /auth/logout`
- **Description**: Ends user session (invalidates token)
- **Authentication**: Required
- **Request Body**: None
- **Response**:
  - `200 OK`: Logout successful
    ```json
    {
      "message": "Successfully logged out"
    }
    ```
  - `401 Unauthorized`: Invalid or expired token

### Get Current User
- **Endpoint**: `GET /auth/me`
- **Description**: Retrieves current user's profile information
- **Authentication**: Required
- **Request Body**: None
- **Response**:
  - `200 OK`: User data retrieved successfully
    ```json
    {
      "id": "uuid",
      "email": "string",
      "name": "string",
      "created_at": "timestamp"
    }
    ```
  - `401 Unauthorized`: Invalid or expired token

## Task Management Endpoints

### Get User's Tasks
- **Endpoint**: `GET /tasks/`
- **Description**: Retrieves all tasks for the authenticated user
- **Authentication**: Required
- **Query Parameters**:
  - `completed` (optional): `true` or `false` to filter by completion status
  - `search` (optional): Search term to filter by title/description
  - `page` (optional): Page number for pagination (default: 1)
  - `per_page` (optional): Items per page (default: 10, max: 100)
- **Response**:
  - `200 OK`: Tasks retrieved successfully
    ```json
    {
      "tasks": [
        {
          "id": "uuid",
          "user_id": "uuid",
          "title": "string",
          "description": "string",
          "completed": "boolean",
          "created_at": "timestamp",
          "updated_at": "timestamp"
        }
      ],
      "total": "number",
      "page": "number",
      "per_page": "number",
      "total_pages": "number"
    }
    ```
  - `401 Unauthorized`: Invalid or expired token

### Create Task
- **Endpoint**: `POST /tasks/`
- **Description**: Creates a new task for the authenticated user
- **Authentication**: Required
- **Request Body**:
  ```json
  {
    "title": "string (required, 1-255 chars)",
    "description": "string (optional, 0-1000 chars)",
    "completed": "boolean (optional, default: false)"
  }
  ```
- **Response**:
  - `201 Created`: Task created successfully
    ```json
    {
      "id": "uuid",
      "user_id": "uuid",
      "title": "string",
      "description": "string",
      "completed": "boolean",
      "created_at": "timestamp",
      "updated_at": "timestamp"
    }
    ```
  - `400 Bad Request`: Invalid input data
  - `401 Unauthorized`: Invalid or expired token

### Get Specific Task
- **Endpoint**: `GET /tasks/{id}`
- **Description**: Retrieves a specific task by ID
- **Authentication**: Required
- **Path Parameter**: `id` (UUID of the task)
- **Response**:
  - `200 OK`: Task retrieved successfully
    ```json
    {
      "id": "uuid",
      "user_id": "uuid",
      "title": "string",
      "description": "string",
      "completed": "boolean",
      "created_at": "timestamp",
      "updated_at": "timestamp"
    }
    ```
  - `401 Unauthorized`: Invalid or expired token
  - `403 Forbidden`: Task belongs to another user
  - `404 Not Found`: Task does not exist

### Update Task
- **Endpoint**: `PUT /tasks/{id}`
- **Description**: Updates an existing task
- **Authentication**: Required
- **Path Parameter**: `id` (UUID of the task)
- **Request Body**:
  ```json
  {
    "title": "string (optional, 1-255 chars)",
    "description": "string (optional, 0-1000 chars)",
    "completed": "boolean (optional)"
  }
  ```
- **Response**:
  - `200 OK`: Task updated successfully
    ```json
    {
      "id": "uuid",
      "user_id": "uuid",
      "title": "string",
      "description": "string",
      "completed": "boolean",
      "created_at": "timestamp",
      "updated_at": "timestamp"
    }
    ```
  - `400 Bad Request`: Invalid input data
  - `401 Unauthorized`: Invalid or expired token
  - `403 Forbidden`: Task belongs to another user
  - `404 Not Found`: Task does not exist

### Delete Task
- **Endpoint**: `DELETE /tasks/{id}`
- **Description**: Deletes a task
- **Authentication**: Required
- **Path Parameter**: `id` (UUID of the task)
- **Response**:
  - `204 No Content`: Task deleted successfully
  - `401 Unauthorized`: Invalid or expired token
  - `403 Forbidden`: Task belongs to another user
  - `404 Not Found`: Task does not exist

### Toggle Task Completion
- **Endpoint**: `PATCH /tasks/{id}/complete`
- **Description**: Toggles the completion status of a task
- **Authentication**: Required
- **Path Parameter**: `id` (UUID of the task)
- **Request Body**:
  ```json
  {
    "completed": "boolean (required)"
  }
  ```
- **Response**:
  - `200 OK`: Task completion status updated
    ```json
    {
      "id": "uuid",
      "user_id": "uuid",
      "title": "string",
      "description": "string",
      "completed": "boolean",
      "created_at": "timestamp",
      "updated_at": "timestamp"
    }
    ```
  - `400 Bad Request`: Invalid input data
  - `401 Unauthorized`: Invalid or expired token
  - `403 Forbidden`: Task belongs to another user
  - `404 Not Found`: Task does not exist

## Error Response Format

All error responses follow the same format:

```json
{
  "detail": "Human-readable error message",
  "code": "error_code_identifier"
}
```

### Common Error Codes
- `INVALID_INPUT`: Request data doesn't meet validation requirements
- `UNAUTHORIZED`: Missing or invalid authentication token
- `FORBIDDEN`: User doesn't have permission for requested resource
- `NOT_FOUND`: Requested resource doesn't exist
- `DUPLICATE_RESOURCE`: Attempting to create duplicate resource
- `RATE_LIMITED`: Too many requests from the same user/IP
- `INTERNAL_ERROR`: Server-side error occurred

## HTTP Status Codes

- `200 OK`: Request successful (GET, PUT, PATCH)
- `201 Created`: New resource created (POST)
- `204 No Content`: Request successful, no content to return (DELETE)
- `400 Bad Request`: Client sent invalid request data
- `401 Unauthorized`: Authentication required or token invalid
- `403 Forbidden`: User lacks permission for resource
- `404 Not Found`: Requested resource doesn't exist
- `409 Conflict`: Resource conflict (e.g., duplicate email)
- `422 Unprocessable Entity`: Validation error in request body
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server-side error

## Rate Limiting

- Authentication endpoints: 10 requests per minute per IP
- Task endpoints: 100 requests per minute per user
- General endpoints: 1000 requests per minute per user

## Request/Response Headers

### Request Headers
- `Authorization`: Required for protected endpoints
- `Content-Type`: `application/json` for JSON requests
- `Accept`: `application/json` for JSON responses

### Response Headers
- `Content-Type`: `application/json`
- `X-RateLimit-Limit`: Request limit per time window
- `X-RateLimit-Remaining`: Remaining requests in current window
- `X-RateLimit-Reset`: Time when rate limit resets

## Versioning

The API is versioned using the URL path. Current version is v1:
- Base path: `/api/v1/` (will be implemented in future versions)
- Current base path: `/api/` (treated as v1)

## Pagination

Collection endpoints support pagination with the following parameters:
- `page`: Page number (1-indexed, default: 1)
- `per_page`: Items per page (default: 10, max: 100)

Response includes pagination metadata:
- `total`: Total number of items
- `page`: Current page number
- `per_page`: Number of items per page
- `total_pages`: Total number of pages