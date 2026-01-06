# Todo Full-Stack Web Application

This is a full-stack Todo application built with Next.js 16+ (frontend), FastAPI (backend), and Neon Serverless PostgreSQL (database). The application features user authentication with Better Auth and JWT tokens, providing a secure multi-user environment with persistent task storage.

## Project Structure

```
hackathon-todo/
├── .specify/                   # Spec-Kit Plus configuration and memory
├── specs/                      # Project specifications
│   ├── overview.md
│   ├── architecture.md
│   ├── features/
│   │   ├── task-crud.md
│   │   └── authentication.md
│   ├── api/
│   │   └── rest-endpoints.md
│   ├── database/
│   │   └── schema.md
│   └── ui/
│       ├── components.md
│       └── pages.md
├── CLAUDE.md                   # Claude Code instructions
├── frontend/                   # Next.js frontend application
│   └── CLAUDE.md
├── backend/                    # FastAPI backend application
│   └── CLAUDE.md
├── docker-compose.yml          # Docker container orchestration
└── README.md                   # This file
```

## Tech Stack

- **Frontend**: Next.js 16+ with App Router
- **Backend**: FastAPI
- **Database**: SQLModel with Neon Serverless PostgreSQL
- **Authentication**: Better Auth with JWT
- **Styling**: Tailwind CSS (or similar)
- **Type Safety**: TypeScript (frontend), Python type hints (backend)

## Features

### Core Task Management
1. **Add Tasks**: Create new tasks with title and description
2. **View Tasks**: Display all tasks for the authenticated user
3. **Update Tasks**: Modify task details including title, description, and completion status
4. **Delete Tasks**: Remove tasks from the system
5. **Mark Complete**: Toggle task completion status

### Multi-User Support
- User registration and authentication
- JWT-based session management
- User data isolation via user_id
- Secure API endpoints requiring authentication

### Persistent Storage
- Neon Serverless PostgreSQL database
- ACID-compliant transactions
- Proper data relationships and constraints

## Setup Instructions

### Prerequisites

- Node.js 18+ (for frontend)
- Python 3.9+ (for backend)
- PostgreSQL (or access to Neon Serverless PostgreSQL)
- Docker (optional, for containerized deployment)

### 1. Environment Configuration

Create `.env` files in both frontend and backend directories:

**Backend (.env in backend/ directory):**
```env
DATABASE_URL="postgresql://username:password@localhost:5432/todo_db"
BETTER_AUTH_SECRET="your-super-secret-jwt-secret-key-here-make-it-long-and-random"
BETTER_AUTH_URL="http://localhost:3000"
NEON_POOL_MIN=1
NEON_POOL_MAX=10
```

**Frontend (.env.local in frontend/ directory):**
```env
NEXT_PUBLIC_API_URL="http://localhost:8000/api"
NEXT_PUBLIC_BETTER_AUTH_URL="http://localhost:3000"
```

### 2. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up the database:
   ```bash
   # Run database migrations (if using Alembic)
   alembic upgrade head
   ```

5. Start the backend server:
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```

### 3. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install Node.js dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Start the development server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. The frontend will be available at `http://localhost:3000`

### 4. Database Setup

1. Create a Neon Serverless PostgreSQL database or set up a local PostgreSQL instance
2. Update the `DATABASE_URL` in your backend `.env` file
3. Run the database migrations to create the required tables

### 5. Better Auth Configuration

1. Better Auth should be configured to work with your application
2. The authentication endpoints will be available at `/api/auth/*`
3. JWT tokens will be issued upon successful login

## Development Workflow

This project follows a spec-driven development approach:

1. **Specifications**: All features are specified in the `specs/` directory
2. **Architecture**: System architecture is documented in `specs/architecture.md`
3. **API Contracts**: REST API endpoints are defined in `specs/api/rest-endpoints.md`
4. **Database Schema**: Database structure is specified in `specs/database/schema.md`
5. **UI Components**: User interface components are specified in `specs/ui/components.md`

## API Endpoints

The backend provides the following API endpoints:

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/me` - Get current user

### Task Management
- `GET /api/tasks/` - Get user's tasks
- `POST /api/tasks/` - Create new task
- `GET /api/tasks/{id}` - Get specific task
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task
- `PATCH /api/tasks/{id}/complete` - Toggle task completion

## Running with Docker

1. Make sure Docker and Docker Compose are installed
2. Update the environment variables in `docker-compose.yml` as needed
3. Run the application:
   ```bash
   docker-compose up --build
   ```

## Testing

### Backend Tests
```bash
cd backend
python -m pytest tests/
```

### Frontend Tests
```bash
cd frontend
npm run test
# or
yarn test
```

## Deployment

### Environment Variables for Production

**Backend:**
```env
DATABASE_URL="postgresql://username:password@neon-host.region.provider.neon.tech/todo_db"
BETTER_AUTH_SECRET="production-jwt-secret-key"
BETTER_AUTH_URL="https://yourdomain.com"
```

**Frontend:**
```env
NEXT_PUBLIC_API_URL="https://api.yourdomain.com/api"
NEXT_PUBLIC_BETTER_AUTH_URL="https://yourdomain.com"
```

## Contributing

1. Follow the spec-driven development approach
2. Update specifications before implementing new features
3. Write tests for new functionality
4. Maintain code quality and follow the established patterns
5. Ensure all components follow the design system

## Troubleshooting

### Common Issues

1. **Database Connection**: Ensure your PostgreSQL server is running and credentials are correct
2. **Authentication**: Verify that BETTER_AUTH_SECRET is properly set and consistent
3. **CORS**: Check that frontend and backend URLs are properly configured for CORS
4. **Environment Variables**: Ensure all required environment variables are set

### Getting Help

- Check the specifications in the `specs/` directory
- Review the Claude Code instructions in each directory
- Consult the architecture documentation