# GitHub Copilot Instructions for QuestLive

## Project Overview
QuestLive is a SaaS platform for real-time Q&A functionality during live events. This document provides guidelines for GitHub Copilot to generate consistent, high-quality code that aligns with the project's architecture and standards.

## Technology Stack

### Frontend
- **React.js 18+** with TypeScript
- **Tailwind CSS** for styling (utility-first approach)
- **Shadcn UI** component library built on Radix UI primitives
- **React Router** for navigation
- **Socket.io Client** for real-time communication
- **React Hook Form** for form handling
- **React Query** for server state management

### Backend
- **Node.js 18+ LTS** with Express.js
- **MySQL 8.0+** with Sequelize ORM
- **Socket.io** for WebSocket communication
- **JWT** for authentication
- **bcryptjs** for password hashing
- **Stripe API** for payment processing
- **Joi** for input validation

## Code Style and Standards

### General Guidelines
- Use **TypeScript** for all new code
- Follow **functional programming** patterns when possible
- Implement **error boundaries** and proper error handling
- Use **async/await** instead of Promise chains
- Implement **proper loading states** for all async operations
- Add **accessibility attributes** (ARIA) to all interactive elements

### React Components
- Use **functional components** with hooks
- Implement **custom hooks** for shared logic
- Follow **single responsibility principle** for components
- Use **React.memo()** for performance optimization when needed
- Prefer **composition over inheritance**
- Use **TypeScript interfaces** for prop definitions

```tsx
// Example component structure
interface ComponentProps {
  title: string;
  onSubmit: (data: FormData) => void;
  isLoading?: boolean;
}

export const ExampleComponent: React.FC<ComponentProps> = ({ 
  title, 
  onSubmit, 
  isLoading = false 
}) => {
  // Component implementation
};
```

### Styling Guidelines
- Use **Tailwind CSS** utility classes exclusively
- Follow **mobile-first** responsive design approach
- Use **Shadcn UI** components as the foundation
- Implement **consistent spacing** using Tailwind spacing scale
- Use **CSS custom properties** for theme variables
- Follow the **design system** color palette

```tsx
// Example styling patterns
<Button 
  className="bg-primary-blue hover:bg-primary-blue-dark text-white px-4 py-2 rounded-md"
  disabled={isLoading}
>
  {isLoading ? 'Processing...' : 'Submit'}
</Button>
```

### State Management
- Use **React Context** for global application state
- Use **React Query** for server state and caching
- Use **useState/useReducer** for local component state
- Implement **proper loading and error states**
- Use **optimistic updates** where appropriate

### API and Backend Patterns
- Follow **RESTful API** conventions
- Use **Sequelize models** with proper validations
- Implement **middleware** for authentication and validation
- Use **try-catch blocks** with proper error handling
- Implement **rate limiting** for public endpoints
- Use **parameterized queries** to prevent SQL injection

```javascript
// Example API endpoint structure
app.post('/api/sessions', authenticate, validateSession, async (req, res) => {
  try {
    const session = await Session.create(req.body);
    res.status(201).json(session);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});
```

### Database Patterns
- Use **Sequelize migrations** for schema changes
- Implement **proper foreign key relationships**
- Use **indexes** on frequently queried columns
- Follow **normalized database design**
- Use **soft deletes** where data recovery is important

### Real-time Communication
- Use **Socket.io rooms** for session-based communication
- Implement **authentication** for WebSocket connections
- Use **event-driven architecture** for real-time updates
- Handle **connection failures** gracefully
- Implement **rate limiting** for socket events

```javascript
// Example Socket.io pattern
io.on('connection', (socket) => {
  socket.on('join-session', async (sessionId) => {
    await socket.join(sessionId);
    socket.to(sessionId).emit('user-joined', socket.userId);
  });
});
```

## Security Guidelines

### Authentication & Authorization
- Always validate **JWT tokens** on protected routes
- Implement **role-based access control** (RBAC)
- Use **bcrypt** for password hashing (min 12 rounds)
- Implement **proper session management**
- Add **CSRF protection** for state-changing operations

### Input Validation
- Use **Joi schemas** for all API input validation
- **Sanitize** all user inputs before database operations
- Implement **rate limiting** on all public endpoints
- **Validate file uploads** with type and size restrictions
- Use **prepared statements** via Sequelize ORM

### Data Protection
- Never store **sensitive payment data**
- Use **environment variables** for all secrets
- Implement **proper CORS** configuration
- Use **HTTPS** for all communications
- Follow **GDPR compliance** for user data

## Component Architecture

### Shadcn UI Integration
- Use **Shadcn UI components** as building blocks
- Customize components using **Tailwind classes**
- Implement **consistent variant patterns**
- Use **Radix UI primitives** for complex components
- Follow **accessibility best practices**

```tsx
// Example Shadcn UI usage
import { Button } from "@/components/ui/button";
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";

<Dialog open={isOpen} onOpenChange={setIsOpen}>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Confirm Action</DialogTitle>
    </DialogHeader>
    {/* Dialog content */}
  </DialogContent>
</Dialog>
```

### Form Handling
- Use **React Hook Form** for all forms
- Implement **real-time validation** with error display
- Use **Joi schemas** for validation rules
- Handle **loading states** during submission
- Provide **clear success/error feedback**

```tsx
// Example form pattern
const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm();

const onSubmit = async (data) => {
  try {
    await submitForm(data);
    toast.success('Form submitted successfully');
  } catch (error) {
    toast.error('Submission failed');
  }
};
```

## File Organization

### Frontend Structure
```
src/
├── components/
│   ├── ui/           # Shadcn UI components
│   ├── forms/        # Form components
│   ├── layout/       # Layout components
│   └── features/     # Feature-specific components
├── hooks/           # Custom React hooks
├── lib/             # Utility functions
├── pages/           # Page components
├── services/        # API services
└── types/           # TypeScript type definitions
```

### Backend Structure
```
server/
├── controllers/     # Route handlers
├── middleware/      # Express middleware
├── models/          # Sequelize models
├── routes/          # Route definitions
├── services/        # Business logic
├── utils/           # Utility functions
└── config/          # Configuration files
```

## Performance Guidelines

### Frontend Performance
- Implement **code splitting** with React.lazy()
- Use **React.memo()** for expensive components
- Implement **virtual scrolling** for large lists
- **Optimize images** with proper formats and lazy loading
- Use **service workers** for caching (future enhancement)

### Backend Performance
- Use **database indexes** on frequently queried columns
- Implement **connection pooling** for database
- Use **compression middleware** for responses
- Cache **frequently accessed data** (Redis for future)
- Monitor **slow queries** and optimize

## Testing Guidelines

### Frontend Testing
- Use **React Testing Library** for component tests
- Test **user interactions** and accessibility
- Mock **API calls** and WebSocket connections
- Test **responsive design** across devices
- Implement **error boundary** testing

### Backend Testing
- Use **Jest** and **Supertest** for API testing
- Test **authentication flows** thoroughly
- Mock **external services** (Stripe, email)
- Test **WebSocket functionality**
- Implement **integration tests** for critical paths

## Error Handling

### Frontend Error Handling
- Implement **error boundaries** for component trees
- Show **user-friendly error messages**
- Provide **retry mechanisms** for failed operations
- Log **errors** to console in development
- Handle **network failures** gracefully

### Backend Error Handling
- Use **consistent error response format**
- Log **errors** with proper context
- Handle **validation errors** with detailed messages
- Implement **graceful degradation** for external services
- Use **HTTP status codes** correctly

## Documentation Standards

### Code Documentation
- Add **JSDoc comments** for complex functions
- Document **API endpoints** with clear examples
- Include **TypeScript interfaces** for all data structures
- Document **component props** and usage examples
- Maintain **README files** for setup instructions

### API Documentation
- Document **request/response schemas**
- Include **authentication requirements**
- Provide **example requests** and responses
- Document **error responses** and status codes
- Keep **API versioning** strategy in mind

---

## Specific Project Patterns

### Question Management
- Questions have **status states** (pending, approved, answered, hidden)
- Implement **real-time updates** for question status changes
- Use **optimistic updates** for better UX
- Handle **question highlighting** (only one at a time)

### Session Management
- Sessions have **join codes** for audience access
- Implement **QR code generation** for easy joining
- Handle **session activation/deactivation** states
- Track **participant counts** in real-time

### Payment Integration
- Use **Stripe Elements** for payment forms
- Handle **subscription lifecycle** events via webhooks
- Implement **plan upgrade/downgrade** flows
- Track **usage limits** and enforce restrictions

### Real-time Features
- Use **Socket.io rooms** for session isolation
- Implement **connection authentication**
- Handle **connection drops** and reconnection
- Rate limit **real-time events** to prevent spam

Remember: Always prioritize user experience, security, and maintainability when generating code suggestions.
