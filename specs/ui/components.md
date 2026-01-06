# UI Components Specification

## Overview

The UI follows modern React best practices with Next.js App Router. Components are designed to be reusable, accessible, and responsive. All components should follow the same design system and styling approach.

## Design System

### Color Palette
- **Primary**: #3B82F6 (Blue-500) - Main interactive elements
- **Secondary**: #6B7280 (Gray-500) - Secondary text and elements
- **Success**: #10B981 (Emerald-500) - Success states and positive actions
- **Warning**: #F59E0B (Amber-500) - Warning states
- **Danger**: #EF4444 (Red-500) - Error states and destructive actions
- **Background**: #FFFFFF (White) - Main background
- **Surface**: #F9FAFB (Gray-50) - Card and surface backgrounds

### Typography
- **Font Family**: System font stack (Inter, Helvetica, Arial, sans-serif)
- **Heading 1**: 2rem, font-weight 700
- **Heading 2**: 1.5rem, font-weight 600
- **Body**: 1rem, font-weight 400
- **Small**: 0.875rem, font-weight 400
- **Label**: 0.875rem, font-weight 500

### Spacing
- **Base Unit**: 0.25rem (4px)
- **Common Spacing**: 1, 2, 3, 4, 6, 8 units (1rem = 16px max)

## Core Components

### 1. Layout Components

#### AppLayout
**Purpose**: Main application layout with navigation
**Props**:
- `children`: ReactNode - Main content
- `user`: User object - Current user data for header

**Features**:
- Responsive navigation sidebar/header
- User profile dropdown
- Mobile-friendly hamburger menu
- Main content area with consistent padding

#### AuthLayout
**Purpose**: Layout for authentication pages
**Props**:
- `children`: ReactNode - Auth form content
- `title`: string - Page title

**Features**:
- Centered auth form container
- Minimal branding
- Consistent spacing and styling

### 2. Navigation Components

#### MainNav
**Purpose**: Main navigation menu
**Props**:
- `user`: User object - Current user data
- `activePage`: string - Current active page identifier

**Features**:
- Responsive design (sidebar on desktop, bottom nav on mobile)
- Active state highlighting
- User profile with dropdown menu
- Logout functionality

#### Breadcrumb
**Purpose**: Breadcrumb navigation
**Props**:
- `items`: Array of {label: string, href?: string}

**Features**:
- Shows current page hierarchy
- Clickable navigation items
- Current page is non-clickable

### 3. Form Components

#### InputField
**Purpose**: Standard text input with validation
**Props**:
- `label`: string - Field label
- `name`: string - Field name
- `type`: string - Input type (text, email, password, etc.)
- `value`: string - Current value
- `onChange`: function - Value change handler
- `error?: string` - Error message to display
- `required?: boolean` - Whether field is required
- `placeholder?: string` - Placeholder text

**Features**:
- Proper label association
- Error state styling
- Required field indicators
- Accessible with proper ARIA attributes

#### TextAreaField
**Purpose**: Multi-line text input
**Props**:
- `label`: string - Field label
- `name`: string - Field name
- `value`: string - Current value
- `onChange`: function - Value change handler
- `error?: string` - Error message
- `required?: boolean` - Whether field is required
- `placeholder?: string` - Placeholder text
- `rows?: number` - Number of rows (default: 3)

**Features**:
- Proper label association
- Resizable by user
- Error state styling
- Character count display (optional)

#### Button
**Purpose**: Interactive button component
**Props**:
- `children`: ReactNode - Button content
- `variant`: 'primary' | 'secondary' | 'danger' | 'ghost' - Style variant
- `size`: 'sm' | 'md' | 'lg' - Size variant
- `loading?: boolean` - Loading state
- `disabled?: boolean` - Disabled state
- `type?: 'button' | 'submit' | 'reset'` - Button type
- `onClick?: function` - Click handler

**Features**:
- Multiple style variants
- Loading state with spinner
- Proper disabled styling
- Accessible with proper ARIA attributes

### 4. Data Display Components

#### TaskCard
**Purpose**: Display individual task information
**Props**:
- `task`: Task object - Task data to display
- `onToggleComplete?: function` - Handler for completion toggle
- `onEdit?: function` - Handler for edit action
- `onDelete?: function` - Handler for delete action

**Features**:
- Title with strikethrough when completed
- Description display
- Completion status indicator
- Action buttons (edit, delete, toggle complete)
- Responsive design

#### TaskList
**Purpose**: Display list of tasks with filtering
**Props**:
- `tasks`: Array of Task objects - Tasks to display
- `onToggleComplete?: function` - Handler for completion toggle
- `onEdit?: function` - Handler for edit action
- `onDelete?: function` - Handler for delete action
- `filter?: 'all' | 'active' | 'completed'` - Filter status

**Features**:
- Filter tabs (All, Active, Completed)
- Empty state message
- Loading state
- Individual task card rendering
- Pagination controls

#### DataTable
**Purpose**: Generic table component for data display
**Props**:
- `columns`: Array of column definitions
- `data`: Array of data objects
- `loading?: boolean` - Loading state
- `emptyMessage?: string` - Message when no data

**Features**:
- Sortable columns
- Responsive design
- Loading skeleton
- Empty state handling

### 5. Feedback Components

#### Alert
**Purpose**: Display important messages
**Props**:
- `type`: 'success' | 'error' | 'warning' | 'info' - Alert type
- `message`: string - Alert message
- `show?: boolean` - Whether to show alert

**Features**:
- Different color schemes per type
- Close button (optional)
- Proper ARIA live region for accessibility

#### LoadingSpinner
**Purpose**: Indicate loading state
**Props**:
- `size?: 'sm' | 'md' | 'lg'` - Spinner size
- `message?: string` - Optional loading message

**Features**:
- Animated spinner
- Accessible loading indication
- Optional text message

#### Modal
**Purpose**: Overlay modal dialog
**Props**:
- `isOpen`: boolean - Whether modal is open
- `onClose`: function - Close handler
- `title`: string - Modal title
- `children`: ReactNode - Modal content
- `size?: 'sm' | 'md' | 'lg'` - Modal size

**Features**:
- Overlay background
- Close button and escape key support
- Proper focus management
- Accessible with ARIA attributes

### 6. Authentication Components

#### LoginForm
**Purpose**: User login form
**Props**:
- `onLogin`: function - Login submission handler
- `loading?: boolean` - Loading state

**Features**:
- Email and password fields
- Form validation
- Submit button with loading state
- Forgot password link
- Error message display

#### RegisterForm
**Purpose**: User registration form
**Props**:
- `onRegister`: function - Registration submission handler
- `loading?: boolean` - Loading state

**Features**:
- Email, password, and name fields
- Password strength indicator
- Form validation
- Submit button with loading state
- Login link

#### UserProfile
**Purpose**: Display and edit user profile
**Props**:
- `user`: User object - Current user data
- `onUpdate?: function` - Update handler

**Features**:
- Display user information
- Edit functionality
- Logout button
- Responsive design

## Page Components

### 1. Authentication Pages

#### LoginPage
**Purpose**: User login page
**Features**:
- Login form component
- "Forgot password" link
- "Create account" link
- Background branding
- Error handling

#### RegisterPage
**Purpose**: User registration page
**Features**:
- Registration form component
- "Already have account" link
- Terms of service agreement
- Background branding
- Error handling

### 2. Main Application Pages

#### DashboardPage
**Purpose**: Main dashboard with task overview
**Features**:
- Welcome message with user name
- Task statistics summary
- Recent tasks list
- Quick add task form
- Navigation to full task list

#### TasksPage
**Purpose**: Main task management page
**Features**:
- Task list component with filtering
- Add new task button
- Search functionality
- Bulk action options
- Pagination controls

#### TaskDetailPage
**Purpose**: Individual task detail and editing
**Features**:
- Task detail display
- Edit form
- Save and cancel buttons
- Delete confirmation
- Back navigation

## Responsive Design

### Breakpoints
- **Mobile**: 0px - 639px
- **Tablet**: 640px - 767px
- **Desktop**: 768px+

### Responsive Behaviors
- Navigation: Bottom bar on mobile, sidebar on desktop
- Forms: Full width on mobile, constrained width on desktop
- Tables: Scrollable horizontal on mobile, normal on desktop
- Grids: Single column on mobile, multiple columns on desktop

## Accessibility

### ARIA Attributes
- Proper landmark roles (main, navigation, banner)
- Live regions for dynamic content updates
- Label associations for form elements
- Focus management for modals and dropdowns

### Keyboard Navigation
- Tab order follows visual flow
- Focus indicators for interactive elements
- Escape key support for modals
- Keyboard shortcuts where appropriate

### Screen Reader Support
- Proper heading hierarchy
- Descriptive labels and text alternatives
- Status updates for loading states
- Error message announcements

## Error Handling Components

### GlobalErrorBoundary
**Purpose**: Catch and display unhandled errors
**Features**:
- Display friendly error message
- Option to return to safe state
- Error reporting capability

### ApiErrorDisplay
**Purpose**: Display API error responses
**Features**:
- Parse and display error messages
- Different styling per error type
- Retry functionality where appropriate

## State Management

### Loading States
- Skeleton loaders for content areas
- Button loading states
- Global loading overlay for major operations
- Optimistic updates where appropriate

### Empty States
- Illustrations for empty data
- Helpful text and next steps
- Action buttons to create content
- Consistent styling across components

## Internationalization
- Components should accept localized strings
- Proper text direction support
- Date and number formatting considerations
- Accessible language identification