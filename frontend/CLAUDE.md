# Frontend Claude Code Instructions

## Frontend Overview

This directory contains the Next.js 16+ frontend application for the Todo Full-Stack Web Application. The frontend provides a responsive user interface that communicates with the backend API.

## Technology Stack

- **Framework**: Next.js 16+ with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS or similar CSS framework
- **State Management**: React hooks and context API
- **API Communication**: fetch API or axios for backend communication

## Frontend Architecture

### Directory Structure
```
frontend/
├── app/                    # Next.js App Router pages
│   ├── (auth)/            # Authentication pages
│   │   ├── login/page.tsx
│   │   ├── register/page.tsx
│   │   └── layout.tsx
│   ├── dashboard/         # Dashboard page
│   │   └── page.tsx
│   ├── tasks/             # Task management pages
│   │   ├── page.tsx      # Task list
│   │   ├── [id]/page.tsx # Task detail/edit
│   │   └── layout.tsx
│   ├── layout.tsx         # Root layout
│   ├── page.tsx           # Home page
│   └── globals.css        # Global styles
├── components/            # Reusable UI components
│   ├── ui/               # Base UI components
│   ├── auth/             # Authentication components
│   ├── tasks/            # Task-related components
│   └── layout/           # Layout components
├── lib/                  # Utility functions and constants
│   ├── api.ts            # API client and endpoints
│   ├── auth.ts           # Authentication utilities
│   └── types.ts          # TypeScript type definitions
└── public/               # Static assets
```

## Component Development Guidelines

### UI Components
- Follow the specifications in `../specs/ui/components.md`
- Use consistent styling with the design system
- Implement responsive design for all screen sizes
- Ensure accessibility with proper ARIA attributes
- Use TypeScript interfaces for props

### Page Components
- Follow Next.js App Router conventions
- Implement proper error handling and loading states
- Use server components where appropriate for initial data fetching
- Use client components for interactive elements
- Implement proper metadata for SEO

## API Integration

### Client-Side API Calls
- Use the API contracts defined in `../specs/api/rest-endpoints.md`
- Implement proper error handling for API responses
- Use loading states during API requests
- Implement retry logic for failed requests
- Handle authentication token management

### Authentication Integration
- Integrate with Better Auth for user authentication
- Implement protected route patterns
- Handle token expiration and refresh
- Implement proper logout functionality

## State Management

### Global State
- Use React Context for authentication state
- Use client-side storage for user preferences
- Implement proper state synchronization with backend
- Handle state persistence across page refreshes

### Local Component State
- Use React hooks (useState, useEffect, etc.) appropriately
- Implement proper cleanup for side effects
- Use custom hooks for complex state logic
- Follow React best practices for performance

## Styling Guidelines

### CSS Framework
- Use Tailwind CSS for utility-first styling
- Implement custom components with consistent design tokens
- Use responsive design principles
- Follow accessibility color contrast guidelines

### Component Styling
- Create reusable component classes
- Implement dark mode support if specified
- Use CSS variables for consistent theming
- Optimize for performance with minimal CSS

## Testing Guidelines

### Unit Tests
- Test individual components in isolation
- Use React Testing Library for component testing
- Test user interactions and state changes
- Implement snapshot testing for component outputs

### Integration Tests
- Test API integration functionality
- Test authentication flows
- Test form validation and submission
- Test navigation between pages

## Performance Optimization

### Bundle Optimization
- Implement code splitting for large components
- Use dynamic imports for non-critical components
- Optimize images and assets
- Implement proper caching strategies

### Rendering Performance
- Use React.memo for components that render frequently
- Implement virtual scrolling for large lists
- Optimize re-renders with proper state management
- Use suspense boundaries for loading states

## Security Considerations

### Client-Side Security
- Never store sensitive data in local storage without encryption
- Implement proper token handling and storage
- Validate user input before sending to backend
- Prevent XSS attacks with proper escaping

### API Security
- Use HTTPS for all API communications
- Implement proper authentication headers
- Handle sensitive data appropriately
- Implement CSRF protection where needed

## Error Handling

### Client-Side Errors
- Display user-friendly error messages
- Implement global error boundaries
- Log errors appropriately
- Provide recovery options where possible

### API Error Handling
- Handle different HTTP status codes appropriately
- Display validation errors from backend
- Implement retry mechanisms for transient failures
- Show loading states during API requests

## Deployment Considerations

### Build Configuration
- Optimize for production builds
- Implement proper environment variable handling
- Configure proper caching headers
- Implement proper asset optimization

### Environment Variables
- Use NEXT_PUBLIC_ prefix for client-side variables
- Handle API URL configuration for different environments
- Implement proper secret management
- Configure different settings for dev/prod environments