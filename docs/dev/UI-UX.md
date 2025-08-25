# User Interface & User Experience Design Document
## QuestLive - Live Q&A Platform for Events

**Document Version:** 1.0  
**Date:** August 25, 2025  
**Project:** QuestLive MVP  
**Document Type:** UI/UX Design Guidelines and Specifications

---

## 1. Executive Summary

### 1.1 Design Overview
QuestLive's UI/UX design prioritizes simplicity, accessibility, and real-time interaction. The interface is designed to work seamlessly across devices, from mobile phones for audience participation to large displays for presentation screens. The design system emphasizes clarity, speed, and ease of use during live events.

### 1.2 Design Philosophy
- **Simplicity First:** Minimal cognitive load for users during live events
- **Mobile-First:** Optimized for mobile audience participation
- **Real-time Feedback:** Immediate visual feedback for all interactions
- **Accessibility:** WCAG 2.1 AA compliance for inclusive design
- **Performance:** Fast loading and responsive interactions

### 1.3 Target User Experience
- **Event Organizers:** Professional, efficient event management interface
- **Audience Members:** Intuitive, friction-free question submission
- **Presenters:** Clean, distraction-free screen display for audiences

---

## 2. Design System Foundation

### 2.1 Color Palette

#### Primary Colors
```css
/* Primary Brand Colors */
--primary-blue: #2563eb;     /* Main brand color */
--primary-blue-dark: #1d4ed8; /* Hover states */
--primary-blue-light: #3b82f6; /* Light accents */

/* Secondary Colors */
--secondary-green: #059669;   /* Success, active states */
--secondary-orange: #ea580c;  /* Warning, highlights */
--secondary-red: #dc2626;     /* Error, danger states */

/* Neutral Colors */
--gray-50: #f9fafb;          /* Background light */
--gray-100: #f3f4f6;         /* Background subtle */
--gray-200: #e5e7eb;         /* Borders light */
--gray-300: #d1d5db;         /* Borders */
--gray-400: #9ca3af;         /* Text muted */
--gray-500: #6b7280;         /* Text secondary */
--gray-600: #4b5563;         /* Text primary */
--gray-700: #374151;         /* Text dark */
--gray-800: #1f2937;         /* Headings */
--gray-900: #111827;         /* Text darkest */
```

#### Semantic Colors
```css
/* Status Colors */
--success: #10b981;          /* Approved questions */
--warning: #f59e0b;          /* Pending questions */
--error: #ef4444;            /* Hidden/deleted questions */
--info: #3b82f6;             /* Highlighted questions */

/* Background Colors */
--bg-primary: #ffffff;       /* Main background */
--bg-secondary: #f9fafb;     /* Card backgrounds */
--bg-accent: #f0f9ff;        /* Highlight backgrounds */
```

### 2.2 Typography

#### Font Stack
```css
/* Primary Font Family */
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 
             'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;

/* Monospace Font (for codes) */
font-family: 'JetBrains Mono', 'Fira Code', 'Monaco', 'Consolas', monospace;
```

#### Type Scale
```css
/* Headings */
--text-xs: 0.75rem;     /* 12px */
--text-sm: 0.875rem;    /* 14px */
--text-base: 1rem;      /* 16px */
--text-lg: 1.125rem;    /* 18px */
--text-xl: 1.25rem;     /* 20px */
--text-2xl: 1.5rem;     /* 24px */
--text-3xl: 1.875rem;   /* 30px */
--text-4xl: 2.25rem;    /* 36px */

/* Line Heights */
--leading-tight: 1.25;
--leading-normal: 1.5;
--leading-relaxed: 1.625;
```

### 2.3 Spacing System
```css
/* Spacing Scale (Tailwind-based) */
--space-1: 0.25rem;     /* 4px */
--space-2: 0.5rem;      /* 8px */
--space-3: 0.75rem;     /* 12px */
--space-4: 1rem;        /* 16px */
--space-5: 1.25rem;     /* 20px */
--space-6: 1.5rem;      /* 24px */
--space-8: 2rem;        /* 32px */
--space-10: 2.5rem;     /* 40px */
--space-12: 3rem;       /* 48px */
--space-16: 4rem;       /* 64px */
```

### 2.4 Border Radius & Shadows
```css
/* Border Radius */
--radius-sm: 0.125rem;   /* 2px */
--radius: 0.375rem;      /* 6px */
--radius-md: 0.5rem;     /* 8px */
--radius-lg: 0.75rem;    /* 12px */
--radius-xl: 1rem;       /* 16px */

/* Shadows */
--shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
--shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
--shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
--shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
```

---

## 3. Component Library (Shadcn UI Integration)

### 3.1 Button Components

#### Primary Button
```tsx
<Button className="bg-primary-blue hover:bg-primary-blue-dark text-white">
  Submit Question
</Button>
```

#### Secondary Button
```tsx
<Button variant="outline" className="border-gray-300 text-gray-700 hover:bg-gray-50">
  Cancel
</Button>
```

#### Danger Button
```tsx
<Button variant="destructive" className="bg-red-600 hover:bg-red-700">
  Delete Question
</Button>
```

### 3.2 Form Components

#### Input Fields
```tsx
<div className="space-y-2">
  <Label htmlFor="question">Your Question</Label>
  <Textarea 
    id="question"
    placeholder="Type your question here..."
    className="min-h-[100px] resize-none"
  />
</div>
```

#### Select Dropdowns
```tsx
<Select>
  <SelectTrigger>
    <SelectValue placeholder="Select session" />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="keynote">Keynote Session</SelectItem>
    <SelectItem value="panel">Panel Discussion</SelectItem>
  </SelectContent>
</Select>
```

### 3.3 Layout Components

#### Card Containers
```tsx
<Card className="border border-gray-200 shadow-sm">
  <CardHeader>
    <CardTitle className="text-lg font-semibold">Session Details</CardTitle>
  </CardHeader>
  <CardContent>
    {/* Content */}
  </CardContent>
</Card>
```

#### Dialog Modals
```tsx
<Dialog>
  <DialogTrigger asChild>
    <Button>Create Session</Button>
  </DialogTrigger>
  <DialogContent className="sm:max-w-md">
    <DialogHeader>
      <DialogTitle>Create New Session</DialogTitle>
    </DialogHeader>
    {/* Dialog content */}
  </DialogContent>
</Dialog>
```

---

## 4. Application Screens and URL Structure

### 4.1 Public Routes (No Authentication Required)

#### Landing and Marketing Pages
```
/ (Root)
├── Landing Page - Marketing homepage
├── /about - About QuestLive platform
├── /pricing - Subscription plans and pricing
├── /contact - Contact information and support
└── /help - Help center and documentation
```

#### Authentication Pages
```
/auth
├── /auth/login - User login page
├── /auth/register - User registration page
├── /auth/forgot-password - Password reset request
├── /auth/reset-password/:token - Password reset form
├── /auth/verify-email/:token - Email verification
└── /auth/resend-verification - Resend verification email
```

#### Session Participation (Guest Access)
```
/join
├── /join/:joinCode - Join session with code
├── /join/:joinCode/guest - Guest participation interface
└── /join/:joinCode/register - Register while joining session
```

#### Screen Display (Public for Presenters)
```
/display
├── /display/:sessionId - Full-screen presentation view
├── /display/:sessionId/qr - QR code display page
└── /display/:sessionId/minimal - Minimal display mode
```

### 4.2 Protected Routes (Authentication Required)

#### Dashboard and Main Navigation
```
/dashboard
├── /dashboard - Main dashboard overview
├── /dashboard/quick-start - New user onboarding
└── /dashboard/tour - Feature tour and tutorials
```

#### Event Management
```
/events
├── /events - Event list and overview
├── /events/create - Create new event
├── /events/:eventId - Event detail view
├── /events/:eventId/edit - Edit event settings
├── /events/:eventId/members - Team member management
├── /events/:eventId/members/invite - Invite team members
├── /events/:eventId/analytics - Event analytics
└── /events/:eventId/settings - Event configuration
```

#### Session Management
```
/sessions
├── /sessions - All sessions overview
├── /sessions/create - Create new session
├── /sessions/:sessionId - Session detail view
├── /sessions/:sessionId/edit - Edit session settings
├── /sessions/:sessionId/manage - Live session management
├── /sessions/:sessionId/moderate - Question moderation panel
├── /sessions/:sessionId/analytics - Session analytics
├── /sessions/:sessionId/export - Export session data
└── /sessions/:sessionId/settings - Session configuration
```

#### Question Management
```
/questions
├── /questions - All questions across sessions
├── /questions/pending - Pending questions needing moderation
├── /questions/answered - Answered questions archive
├── /questions/hidden - Hidden questions management
└── /questions/search - Search across all questions
```

#### Team and Collaboration
```
/team
├── /team - Team members overview
├── /team/invitations - Pending invitations
├── /team/roles - Role management
└── /team/activity - Team activity log
```

#### User Account Management
```
/account
├── /account/profile - User profile settings
├── /account/password - Change password
├── /account/email - Change email address
├── /account/notifications - Notification preferences
├── /account/privacy - Privacy settings
├── /account/export - Export user data
└── /account/delete - Delete account
```

#### Billing and Subscription
```
/billing
├── /billing - Billing overview and current plan
├── /billing/plans - Available subscription plans
├── /billing/upgrade - Upgrade subscription
├── /billing/downgrade - Downgrade subscription
├── /billing/payment-methods - Manage payment methods
├── /billing/invoices - Invoice history
├── /billing/usage - Usage statistics and limits
└── /billing/cancel - Cancel subscription
```

#### Analytics and Reporting
```
/analytics
├── /analytics - Main analytics dashboard
├── /analytics/events - Event performance analytics
├── /analytics/sessions - Session engagement metrics
├── /analytics/questions - Question activity analysis
├── /analytics/users - User behavior insights
├── /analytics/reports - Custom report builder
└── /analytics/export - Export analytics data
```

#### Settings and Configuration
```
/settings
├── /settings - General application settings
├── /settings/appearance - Theme and display preferences
├── /settings/notifications - Notification settings
├── /settings/integrations - Third-party integrations
├── /settings/api - API key management
├── /settings/webhooks - Webhook configuration
└── /settings/advanced - Advanced configuration options
```

### 4.3 API Endpoints Structure

#### Authentication API
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
POST   /api/auth/verify-email
```

#### User Management API
```
GET    /api/users/me
PUT    /api/users/me
DELETE /api/users/me
GET    /api/users/me/events
GET    /api/users/me/sessions
```

#### Event Management API
```
GET    /api/events
POST   /api/events
GET    /api/events/:id
PUT    /api/events/:id
DELETE /api/events/:id
GET    /api/events/:id/members
POST   /api/events/:id/members/invite
DELETE /api/events/:id/members/:userId
```

#### Session Management API
```
GET    /api/sessions
POST   /api/sessions
GET    /api/sessions/:id
PUT    /api/sessions/:id
DELETE /api/sessions/:id
POST   /api/sessions/:id/activate
POST   /api/sessions/:id/deactivate
GET    /api/sessions/:id/questions
GET    /api/sessions/:id/analytics
```

#### Question Management API
```
GET    /api/questions
POST   /api/questions
GET    /api/questions/:id
PUT    /api/questions/:id
DELETE /api/questions/:id
POST   /api/questions/:id/highlight
POST   /api/questions/:id/approve
POST   /api/questions/:id/hide
POST   /api/questions/:id/answer
```

#### Billing API
```
GET    /api/billing/subscription
POST   /api/billing/create-checkout-session
POST   /api/billing/create-portal-session
GET    /api/billing/invoices
GET    /api/billing/usage
POST   /api/webhooks/stripe
```

### 4.4 WebSocket Events Structure

#### Client to Server Events
```
join-session          - Join a session room
leave-session         - Leave a session room
submit-question       - Submit a new question
moderate-question     - Moderate a question (highlight/hide/approve)
session-status-change - Change session active/inactive status
typing-start          - User started typing
typing-stop           - User stopped typing
```

#### Server to Client Events
```
question-added        - New question submitted
question-updated      - Question status changed
question-highlighted  - Question highlighted for display
question-hidden       - Question hidden by moderator
session-status-changed - Session active/inactive status changed
participant-joined    - New participant joined session
participant-left      - Participant left session
participant-count     - Updated participant count
moderator-joined      - Moderator joined session
typing-status         - Someone is typing status
```

### 4.5 Mobile-Specific Routes

#### Progressive Web App (PWA) Routes
```
/mobile
├── /mobile/join/:joinCode - Mobile-optimized session joining
├── /mobile/questions/:sessionId - Mobile question feed
├── /mobile/submit/:sessionId - Mobile question submission
└── /mobile/offline - Offline mode page
```

#### Deep Link Support
```
questlive://join/:joinCode - Native app deep link to join session
questlive://session/:sessionId - Deep link to session
questlive://event/:eventId - Deep link to event
```

### 4.6 Error and Special Pages

#### Error Pages
```
/404 - Page not found
/500 - Internal server error
/503 - Service unavailable
/offline - Offline mode page
/maintenance - Maintenance mode page
```

#### Legal and Compliance Pages
```
/legal
├── /legal/privacy - Privacy policy
├── /legal/terms - Terms of service
├── /legal/cookies - Cookie policy
└── /legal/gdpr - GDPR compliance information
```

### 4.7 Admin Routes (Future Enhancement)

#### System Administration
```
/admin
├── /admin/dashboard - Admin dashboard
├── /admin/users - User management
├── /admin/events - Event oversight
├── /admin/sessions - Session monitoring
├── /admin/analytics - System analytics
├── /admin/billing - Billing oversight
├── /admin/support - Support tickets
└── /admin/system - System configuration
```

### 4.8 Route Protection and Middleware

#### Authentication Middleware
```typescript
// Route protection patterns
const PublicRoute = ({ children }) => {
  // Accessible without authentication
};

const ProtectedRoute = ({ children }) => {
  // Requires valid authentication
  // Redirects to /auth/login if not authenticated
};

const SubscriptionRoute = ({ children, requiredPlan = 'paid' }) => {
  // Requires specific subscription plan
  // Redirects to /billing/upgrade if plan insufficient
};

const AdminRoute = ({ children }) => {
  // Requires admin privileges
  // Returns 403 error if not admin
};
```

#### Role-based Access Control
```typescript
// Route access levels
enum AccessLevel {
  PUBLIC = 'public',           // No authentication required
  AUTHENTICATED = 'auth',      // Valid user session required
  TEAM_MEMBER = 'member',      // Event team member required
  EVENT_OWNER = 'owner',       // Event owner required
  PAID_PLAN = 'paid',         // Paid subscription required
  ADMIN = 'admin'             // Admin privileges required
}
```

### 4.9 URL Parameter Patterns

#### Dynamic Route Parameters
```typescript
// Parameter types and validation
interface RouteParams {
  eventId: string;           // UUID format: /events/123e4567-e89b-12d3
  sessionId: string;         // UUID format: /sessions/123e4567-e89b-12d3
  questionId: string;        // UUID format: /questions/123e4567-e89b-12d3
  joinCode: string;          // 8-character code: /join/ABCD1234
  userId: string;            // UUID format: /users/123e4567-e89b-12d3
  token: string;             // JWT or verification token
}

// Query parameter patterns
interface QueryParams {
  page?: number;             // Pagination: ?page=2
  limit?: number;            // Items per page: ?limit=20
  sort?: string;             // Sorting: ?sort=created_at
  order?: 'asc' | 'desc';    // Sort order: ?order=desc
  filter?: string;           // Filtering: ?filter=active
  search?: string;           // Search terms: ?search=keyword
  tab?: string;              // Active tab: ?tab=pending
}
```

### 4.10 Breadcrumb Navigation Structure

#### Hierarchical Navigation
```typescript
// Breadcrumb patterns for complex navigation
const breadcrumbPatterns = {
  '/events/:eventId/sessions/:sessionId/moderate': [
    { label: 'Events', href: '/events' },
    { label: 'Event Name', href: '/events/:eventId' },
    { label: 'Sessions', href: '/events/:eventId' },
    { label: 'Session Name', href: '/sessions/:sessionId' },
    { label: 'Moderate', href: '/sessions/:sessionId/moderate' }
  ],
  
  '/billing/invoices/:invoiceId': [
    { label: 'Billing', href: '/billing' },
    { label: 'Invoices', href: '/billing/invoices' },
    { label: 'Invoice #123', href: '/billing/invoices/:invoiceId' }
  ]
};
```

---

## 5. User Interface Layouts

### 4.1 Dashboard Layout (Event Organizers)

#### Header Navigation
```
┌─────────────────────────────────────────────────────────────┐
│ [QuestLive Logo] [Event Dropdown] [Notifications] [Profile] │
└─────────────────────────────────────────────────────────────┘
```

#### Sidebar Navigation
```
┌─────────────────┐
│ Dashboard       │
│ Events          │
│ Sessions        │
│ Team Members    │
│ Analytics       │
│ Billing         │
│ Settings        │
└─────────────────┘
```

#### Main Content Area
```
┌─────────────────────────────────────────────────────────────┐
│ [Breadcrumb Navigation]                                     │
├─────────────────────────────────────────────────────────────┤
│ [Page Title] [Action Buttons]                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ [Main Content Grid/List]                                    │
│                                                             │
│ [Cards/Tables/Forms based on context]                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Session Management Interface

#### Session Overview Cards
```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  <Card className="relative">
    <div className="absolute top-4 right-4">
      <Badge variant={session.isActive ? "default" : "secondary"}>
        {session.isActive ? "Active" : "Offline"}
      </Badge>
    </div>
    <CardHeader>
      <CardTitle className="text-xl">{session.name}</CardTitle>
      <CardDescription>{session.description}</CardDescription>
    </CardHeader>
    <CardContent>
      <div className="space-y-2">
        <div className="flex justify-between text-sm">
          <span>Join Code:</span>
          <code className="bg-gray-100 px-2 py-1 rounded">
            {session.joinCode}
          </code>
        </div>
        <div className="flex justify-between text-sm">
          <span>Questions:</span>
          <span>{session.questionCount}</span>
        </div>
      </div>
    </CardContent>
    <CardFooter className="flex gap-2">
      <Button size="sm" variant="outline">Manage</Button>
      <Button size="sm">View Live</Button>
    </CardFooter>
  </Card>
</div>
```

### 4.3 Question Moderation Interface

#### Question List Layout
```tsx
<div className="space-y-4">
  {questions.map(question => (
    <Card key={question.id} className={cn(
      "transition-all duration-200",
      question.isHighlighted && "ring-2 ring-blue-500 bg-blue-50",
      question.status === 'answered' && "opacity-75 bg-gray-50"
    )}>
      <CardHeader className="pb-3">
        <div className="flex items-start justify-between">
          <div className="flex items-center gap-2">
            <Avatar className="h-8 w-8">
              <AvatarFallback>{question.authorName[0]}</AvatarFallback>
            </Avatar>
            <div>
              <p className="font-medium text-sm">{question.authorName}</p>
              <p className="text-xs text-gray-500">
                {formatTimeAgo(question.createdAt)}
              </p>
            </div>
          </div>
          <StatusBadge status={question.status} />
        </div>
      </CardHeader>
      <CardContent className="pt-0">
        <p className="text-gray-700">{question.content}</p>
      </CardContent>
      <CardFooter className="flex gap-2">
        <Button 
          size="sm" 
          variant={question.isHighlighted ? "default" : "outline"}
          onClick={() => toggleHighlight(question.id)}
        >
          {question.isHighlighted ? "Unhighlight" : "Highlight"}
        </Button>
        <Button 
          size="sm" 
          variant="outline"
          onClick={() => markAnswered(question.id)}
        >
          Mark Answered
        </Button>
        <Button 
          size="sm" 
          variant="ghost"
          onClick={() => hideQuestion(question.id)}
        >
          Hide
        </Button>
      </CardFooter>
    </Card>
  ))}
</div>
```

---

## 5. Mobile-First Responsive Design

### 5.1 Breakpoint System
```css
/* Tailwind CSS Breakpoints */
sm: 640px   /* Small devices (phones) */
md: 768px   /* Medium devices (tablets) */
lg: 1024px  /* Large devices (laptops) */
xl: 1280px  /* Extra large devices (desktops) */
2xl: 1536px /* 2X large devices (large desktops) */
```

### 5.2 Mobile Question Submission Interface

#### Mobile Layout Stack
```tsx
<div className="min-h-screen bg-gray-50 p-4">
  {/* Header */}
  <div className="mb-6">
    <h1 className="text-2xl font-bold text-center">{session.name}</h1>
    <p className="text-gray-600 text-center mt-2">{event.name}</p>
  </div>

  {/* Question Form */}
  <Card className="mb-6">
    <CardHeader>
      <CardTitle className="text-lg">Ask a Question</CardTitle>
    </CardHeader>
    <CardContent>
      <form className="space-y-4">
        <div>
          <Label htmlFor="name">Your Name (Optional)</Label>
          <Input 
            id="name" 
            placeholder="Anonymous" 
            className="mt-1"
          />
        </div>
        <div>
          <Label htmlFor="question">Question</Label>
          <Textarea 
            id="question"
            placeholder="What would you like to ask?"
            className="mt-1 min-h-[120px] resize-none"
            maxLength={500}
          />
        </div>
        <Button className="w-full" size="lg">
          Submit Question
        </Button>
      </form>
    </CardContent>
  </Card>

  {/* Recent Questions */}
  <div className="space-y-4">
    <h2 className="text-lg font-semibold">Recent Questions</h2>
    {/* Question cards optimized for mobile */}
  </div>
</div>
```

### 5.3 Mobile Navigation Patterns

#### Bottom Tab Navigation (Mobile)
```tsx
<div className="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200">
  <div className="flex">
    <NavItem icon={Home} label="Dashboard" active />
    <NavItem icon={MessageSquare} label="Sessions" />
    <NavItem icon={Users} label="Team" />
    <NavItem icon={Settings} label="Settings" />
  </div>
</div>
```

#### Hamburger Menu (Mobile)
```tsx
<Sheet>
  <SheetTrigger asChild>
    <Button variant="ghost" size="sm">
      <Menu className="h-5 w-5" />
    </Button>
  </SheetTrigger>
  <SheetContent side="left" className="w-80">
    <nav className="mt-8 space-y-4">
      <NavLink href="/dashboard">Dashboard</NavLink>
      <NavLink href="/events">Events</NavLink>
      <NavLink href="/sessions">Sessions</NavLink>
      {/* More navigation items */}
    </nav>
  </SheetContent>
</Sheet>
```

---

## 6. Screen Display Interface

### 6.1 Presentation View Layout

#### Full-Screen Display Design
```tsx
<div className="min-h-screen bg-gradient-to-br from-blue-900 to-blue-700 text-white p-8">
  {/* Header Information */}
  <div className="mb-8">
    <h1 className="text-4xl font-bold mb-2">{session.name}</h1>
    <p className="text-xl text-blue-200">{event.name}</p>
  </div>

  {/* Main Content Area */}
  <div className="grid grid-cols-1 lg:grid-cols-3 gap-8 h-[calc(100vh-200px)]">
    
    {/* Highlighted Question (Main Display) */}
    <div className="lg:col-span-2">
      {highlightedQuestion ? (
        <Card className="h-full bg-white/10 backdrop-blur border-white/20">
          <CardHeader>
            <div className="flex items-center gap-3">
              <div className="w-3 h-3 bg-yellow-400 rounded-full animate-pulse"></div>
              <span className="text-lg font-medium">Featured Question</span>
            </div>
          </CardHeader>
          <CardContent className="flex-1 flex items-center">
            <blockquote className="text-3xl lg:text-4xl font-light leading-relaxed">
              "{highlightedQuestion.content}"
            </blockquote>
          </CardContent>
          <CardFooter>
            <div className="flex items-center gap-2 text-blue-200">
              <User className="w-4 h-4" />
              <span>{highlightedQuestion.authorName}</span>
            </div>
          </CardFooter>
        </Card>
      ) : (
        <div className="h-full flex items-center justify-center">
          <div className="text-center text-blue-200">
            <MessageSquare className="w-16 h-16 mx-auto mb-4 opacity-50" />
            <p className="text-xl">No question highlighted</p>
            <p className="text-sm mt-2">Waiting for moderator to highlight a question</p>
          </div>
        </div>
      )}
    </div>

    {/* Recent Questions Sidebar */}
    <div className="lg:col-span-1">
      <Card className="h-full bg-white/5 backdrop-blur border-white/10">
        <CardHeader>
          <CardTitle className="text-lg">Recent Questions</CardTitle>
        </CardHeader>
        <CardContent className="space-y-3 overflow-y-auto">
          {recentQuestions.map(question => (
            <div 
              key={question.id}
              className="p-3 bg-white/5 rounded-lg border border-white/10"
            >
              <p className="text-sm line-clamp-3">{question.content}</p>
              <div className="flex items-center gap-2 mt-2 text-xs text-blue-200">
                <User className="w-3 h-3" />
                <span>{question.authorName}</span>
              </div>
            </div>
          ))}
        </CardContent>
      </Card>
    </div>
  </div>

  {/* Footer Information */}
  <div className="mt-8 flex justify-between items-center text-blue-200">
    <div className="flex items-center gap-2">
      <div className="w-2 h-2 bg-green-400 rounded-full"></div>
      <span>Live Session</span>
    </div>
    <div className="flex items-center gap-4">
      <span>{questions.length} questions</span>
      <span>Join: {session.joinCode}</span>
    </div>
  </div>
</div>
```

### 6.2 QR Code Display
```tsx
<Card className="max-w-sm mx-auto bg-white">
  <CardHeader className="text-center">
    <CardTitle>Join This Session</CardTitle>
  </CardHeader>
  <CardContent className="flex flex-col items-center space-y-4">
    <QRCodeDisplay 
      value={`${baseUrl}/join/${session.joinCode}`}
      size={200}
    />
    <div className="text-center">
      <p className="text-sm text-gray-600 mb-2">
        Scan to join or visit:
      </p>
      <code className="bg-gray-100 px-3 py-2 rounded text-lg font-mono">
        {session.joinCode}
      </code>
    </div>
  </CardContent>
</Card>
```

---

## 7. User Experience Flows

### 7.1 Event Organizer Workflow

#### 1. Registration & Setup Flow
```
Registration → Email Verification → Default Event Creation → 
Dashboard Tour → First Session Creation → Team Invitation (Optional)
```

#### 2. Session Management Flow
```
Create Session → Configure Settings → Generate Join Code → 
Share with Audience → Monitor Questions → Moderate in Real-time → 
End Session → Review Analytics
```

### 7.2 Audience Member Workflow

#### 1. Joining a Session
```
Scan QR Code/Click Link → Choose Name (Guest) or Sign Up → 
Enter Session → Submit Questions → View Other Questions
```

#### 2. Question Submission Flow
```
Type Question → Preview → Submit → Confirmation → 
See in Question Feed → Track Status Updates
```

### 7.3 Presenter Workflow

#### 1. Screen Display Setup
```
Open Display URL → Full Screen Mode → 
Monitor Highlighted Questions → Request Question Changes
```

---

## 8. Accessibility Guidelines

### 8.1 WCAG 2.1 Compliance

#### Color Contrast
- **Normal Text:** Minimum 4.5:1 contrast ratio
- **Large Text:** Minimum 3:1 contrast ratio
- **UI Components:** Minimum 3:1 contrast ratio

#### Keyboard Navigation
```tsx
// Focus management example
<Button 
  onKeyDown={(e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      handleSubmit();
    }
  }}
  className="focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
>
  Submit Question
</Button>
```

#### Screen Reader Support
```tsx
<div>
  <h2 id="questions-heading" className="sr-only">
    Questions for {session.name}
  </h2>
  <ul role="list" aria-labelledby="questions-heading">
    {questions.map(question => (
      <li key={question.id} className="mb-4">
        <article 
          aria-label={`Question by ${question.authorName}`}
          className="border rounded-lg p-4"
        >
          <header className="mb-2">
            <h3 className="sr-only">Question author and time</h3>
            <div className="flex justify-between">
              <span className="font-medium">{question.authorName}</span>
              <time dateTime={question.createdAt}>
                {formatTimeAgo(question.createdAt)}
              </time>
            </div>
          </header>
          <p>{question.content}</p>
          <div className="mt-2" role="status" aria-live="polite">
            Status: {question.status}
          </div>
        </article>
      </li>
    ))}
  </ul>
</div>
```

### 8.2 Inclusive Design Features

#### Form Labels and Instructions
```tsx
<div className="space-y-2">
  <Label htmlFor="question" className="text-sm font-medium">
    Your Question *
  </Label>
  <Textarea
    id="question"
    required
    aria-describedby="question-help question-error"
    className="min-h-[100px]"
    maxLength={500}
  />
  <p id="question-help" className="text-xs text-gray-500">
    Ask anything related to the session topic (max 500 characters)
  </p>
  {error && (
    <p id="question-error" className="text-xs text-red-600" role="alert">
      {error}
    </p>
  )}
</div>
```

#### Loading States and Feedback
```tsx
<Button disabled={isSubmitting} className="w-full">
  {isSubmitting ? (
    <>
      <Loader2 className="mr-2 h-4 w-4 animate-spin" />
      <span>Submitting...</span>
      <span className="sr-only">Please wait, submitting your question</span>
    </>
  ) : (
    'Submit Question'
  )}
</Button>
```

---

## 9. Real-time UI Updates

### 9.1 WebSocket Integration Patterns

#### Question Status Updates
```tsx
// Real-time status indicator
<Badge 
  variant={getStatusVariant(question.status)}
  className={cn(
    "transition-all duration-300",
    question.isHighlighted && "animate-pulse"
  )}
>
  {question.status === 'highlighted' && (
    <Star className="w-3 h-3 mr-1" />
  )}
  {getStatusLabel(question.status)}
</Badge>
```

#### Live Participant Count
```tsx
<div className="flex items-center gap-2 text-sm text-gray-500">
  <Users className="w-4 h-4" />
  <span className="tabular-nums">
    {participantCount} participant{participantCount !== 1 ? 's' : ''}
  </span>
  <div className="w-2 h-2 bg-green-500 rounded-full animate-pulse" />
</div>
```

### 9.2 Optimistic UI Updates

#### Question Submission
```tsx
const handleSubmitQuestion = async (content: string) => {
  // Optimistic update
  const tempQuestion = {
    id: `temp-${Date.now()}`,
    content,
    authorName: userName,
    status: 'pending',
    createdAt: new Date().toISOString(),
    isOptimistic: true
  };
  
  setQuestions(prev => [tempQuestion, ...prev]);
  
  try {
    const response = await submitQuestion(content);
    // Replace optimistic update with real data
    setQuestions(prev => 
      prev.map(q => q.id === tempQuestion.id ? response.data : q)
    );
  } catch (error) {
    // Remove optimistic update on error
    setQuestions(prev => 
      prev.filter(q => q.id !== tempQuestion.id)
    );
    showError('Failed to submit question');
  }
};
```

---

## 10. Performance Optimization

### 10.1 Image and Asset Optimization

#### Lazy Loading
```tsx
<img 
  src={user.avatar} 
  alt={`${user.name}'s avatar`}
  loading="lazy"
  className="w-8 h-8 rounded-full"
  onError={(e) => {
    e.currentTarget.src = '/default-avatar.png';
  }}
/>
```

#### SVG Icons (Lucide React)
```tsx
import { MessageSquare, Users, Settings } from 'lucide-react';

// Optimized icon usage
<MessageSquare className="w-5 h-5 text-gray-600" />
```

### 10.2 Code Splitting and Lazy Loading

#### Route-based Code Splitting
```tsx
const Dashboard = lazy(() => import('./pages/Dashboard'));
const SessionManagement = lazy(() => import('./pages/SessionManagement'));
const Analytics = lazy(() => import('./pages/Analytics'));

function App() {
  return (
    <Router>
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/sessions" element={<SessionManagement />} />
          <Route path="/analytics" element={<Analytics />} />
        </Routes>
      </Suspense>
    </Router>
  );
}
```

#### Component Lazy Loading
```tsx
const QuestionModerationPanel = lazy(() => 
  import('./components/QuestionModerationPanel')
);

// Usage with loading state
{showModerationPanel && (
  <Suspense fallback={<Skeleton className="h-96 w-full" />}>
    <QuestionModerationPanel sessionId={sessionId} />
  </Suspense>
)}
```

---

## 11. Error Handling and Edge Cases

### 11.1 Error States

#### Network Error Display
```tsx
<Alert variant="destructive" className="mb-4">
  <AlertTriangle className="h-4 w-4" />
  <AlertTitle>Connection Error</AlertTitle>
  <AlertDescription>
    Unable to connect to the server. Please check your internet connection and try again.
    <Button variant="outline" size="sm" className="mt-2" onClick={retry}>
      Retry
    </Button>
  </AlertDescription>
</Alert>
```

#### Empty States
```tsx
<div className="text-center py-12">
  <MessageSquare className="w-12 h-12 text-gray-400 mx-auto mb-4" />
  <h3 className="text-lg font-medium text-gray-900 mb-2">
    No questions yet
  </h3>
  <p className="text-gray-500 mb-4">
    Be the first to ask a question in this session.
  </p>
  <Button onClick={() => focusQuestionInput()}>
    Ask a Question
  </Button>
</div>
```

### 11.2 Loading States

#### Skeleton Loaders
```tsx
function QuestionSkeleton() {
  return (
    <Card className="p-4">
      <div className="flex items-start space-x-3">
        <Skeleton className="h-8 w-8 rounded-full" />
        <div className="space-y-2 flex-1">
          <Skeleton className="h-4 w-24" />
          <Skeleton className="h-4 w-full" />
          <Skeleton className="h-4 w-3/4" />
        </div>
      </div>
    </Card>
  );
}
```

#### Progressive Loading
```tsx
function SessionDashboard() {
  const { data: sessions, isLoading, error } = useQuery('sessions', fetchSessions);
  
  if (isLoading) {
    return (
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        {Array.from({ length: 6 }).map((_, i) => (
          <SessionCardSkeleton key={i} />
        ))}
      </div>
    );
  }
  
  if (error) {
    return <ErrorMessage error={error} onRetry={refetch} />;
  }
  
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      {sessions.map(session => (
        <SessionCard key={session.id} session={session} />
      ))}
    </div>
  );
}
```

---

## 12. Micro-interactions and Animations

### 12.1 Transition Animations

#### Page Transitions
```css
/* Smooth page transitions */
.page-transition-enter {
  opacity: 0;
  transform: translateY(20px);
}

.page-transition-enter-active {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 300ms ease-out, transform 300ms ease-out;
}

.page-transition-exit {
  opacity: 1;
  transform: translateY(0);
}

.page-transition-exit-active {
  opacity: 0;
  transform: translateY(-20px);
  transition: opacity 200ms ease-in, transform 200ms ease-in;
}
```

#### Button Hover Effects
```tsx
<Button className={cn(
  "transition-all duration-200",
  "hover:scale-105 hover:shadow-md",
  "active:scale-95",
  "focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
)}>
  Submit Question
</Button>
```

### 12.2 Real-time Feedback Animations

#### Question Highlight Animation
```tsx
<Card className={cn(
  "transition-all duration-500 ease-in-out",
  question.isHighlighted && [
    "ring-2 ring-blue-500",
    "bg-blue-50",
    "transform scale-105",
    "shadow-lg"
  ]
)}>
  {question.isHighlighted && (
    <div className="absolute top-2 right-2">
      <Star className="w-5 h-5 text-yellow-500 animate-pulse" />
    </div>
  )}
  {/* Question content */}
</Card>
```

#### Toast Notifications
```tsx
// Success toast for question submission
toast.success("Question submitted successfully!", {
  description: "Your question will appear once approved by the moderator.",
  action: {
    label: "View",
    onClick: () => scrollToQuestion(questionId),
  },
});

// Error toast for failed submission
toast.error("Failed to submit question", {
  description: "Please check your connection and try again.",
  action: {
    label: "Retry",
    onClick: () => handleRetrySubmission(),
  },
});
```

---

## 13. Theme and Customization

### 13.1 Dark Mode Support

#### CSS Variables for Theme Switching
```css
/* Light theme (default) */
:root {
  --background: 0 0% 100%;
  --foreground: 222.2 84% 4.9%;
  --primary: 221.2 83.2% 53.3%;
  --primary-foreground: 210 40% 98%;
}

/* Dark theme */
[data-theme="dark"] {
  --background: 222.2 84% 4.9%;
  --foreground: 210 40% 98%;
  --primary: 217.2 91.2% 59.8%;
  --primary-foreground: 222.2 84% 4.9%;
}
```

#### Theme Toggle Component
```tsx
function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  
  return (
    <Button
      variant="outline"
      size="sm"
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
    >
      {theme === 'light' ? (
        <Moon className="h-4 w-4" />
      ) : (
        <Sun className="h-4 w-4" />
      )}
      <span className="sr-only">Toggle theme</span>
    </Button>
  );
}
```

### 13.2 Brand Customization (Future Enhancement)

#### Custom CSS Properties
```css
/* Customizable brand colors */
:root {
  --brand-primary: var(--custom-primary, #2563eb);
  --brand-secondary: var(--custom-secondary, #059669);
  --brand-accent: var(--custom-accent, #ea580c);
}
```

---

## 14. Testing and Quality Assurance

### 14.1 Visual Testing Checklist

#### Cross-browser Compatibility
- [ ] Chrome (latest 2 versions)
- [ ] Firefox (latest 2 versions)
- [ ] Safari (latest 2 versions)
- [ ] Edge (latest 2 versions)

#### Device Testing
- [ ] iPhone (SE, 12, 14 Pro)
- [ ] Android (Galaxy S21, Pixel 6)
- [ ] iPad (9th gen, Pro)
- [ ] Desktop (1920x1080, 2560x1440)

#### Accessibility Testing
- [ ] Screen reader compatibility (NVDA, JAWS, VoiceOver)
- [ ] Keyboard navigation flow
- [ ] Color contrast validation
- [ ] Focus indicator visibility

### 14.2 Performance Testing

#### Core Web Vitals Targets
- **Largest Contentful Paint (LCP):** < 2.5s
- **First Input Delay (FID):** < 100ms
- **Cumulative Layout Shift (CLS):** < 0.1

#### Loading Performance
- [ ] Initial page load < 3s on 3G
- [ ] Real-time updates < 2s latency
- [ ] Image optimization and lazy loading
- [ ] JavaScript bundle size optimization

---

## 15. Implementation Phases

### 15.1 Phase 1: Core Components (Week 1-2)
- [ ] Design system setup with Tailwind CSS
- [ ] Shadcn UI component integration
- [ ] Basic layout components (headers, navigation, cards)
- [ ] Form components (inputs, buttons, selectors)
- [ ] Authentication UI (login, register, forgot password)

### 15.2 Phase 2: Dashboard and Management (Week 3-4)
- [ ] Dashboard layout and navigation
- [ ] Event management interface
- [ ] Session creation and management
- [ ] Team member invitation flow
- [ ] Basic settings pages

### 15.3 Phase 3: Real-time Q&A Interface (Week 5-6)
- [ ] Question submission interface (mobile-optimized)
- [ ] Question moderation panel
- [ ] Real-time updates and WebSocket integration
- [ ] Screen display interface for presentations
- [ ] Question status management

### 15.4 Phase 4: Polish and Optimization (Week 7-8)
- [ ] Loading states and error handling
- [ ] Accessibility improvements
- [ ] Performance optimization
- [ ] Cross-device testing and fixes
- [ ] Final UI polish and animations

---

## 16. Future Enhancements

### 16.1 Advanced Features (Post-MVP)
- **Advanced Analytics Dashboard:** Charts and insights
- **Custom Branding:** Brand colors, logos, themes
- **Advanced Moderation:** AI-powered content filtering
- **Question Voting:** Audience upvoting system
- **Multi-language Support:** Internationalization

### 16.2 Technical Improvements
- **Progressive Web App (PWA):** Offline functionality
- **Advanced Animations:** Framer Motion integration
- **Voice Questions:** Speech-to-text integration
- **Advanced Search:** Full-text search with filters
- **Export Features:** PDF reports, question exports

---

## 17. Conclusion

This UI/UX design document provides a comprehensive foundation for building QuestLive's user interface. The design system emphasizes:

- **Usability:** Intuitive interfaces for all user types
- **Performance:** Fast, responsive interactions
- **Accessibility:** Inclusive design for all users
- **Scalability:** Flexible components for future growth
- **Consistency:** Cohesive design language throughout

The combination of Tailwind CSS and Shadcn UI provides a robust foundation for rapid development while maintaining design quality and consistency.

---

## 18. Appendices

### 18.1 Design Resources
- **Figma Design System:** [Link to be created]
- **Component Storybook:** [Link to be created]
- **Icon Library:** Lucide React icons
- **Font:** Inter from Google Fonts

### 18.2 Reference Links
- **Tailwind CSS Documentation:** https://tailwindcss.com/docs
- **Shadcn UI Components:** https://ui.shadcn.com/docs
- **WCAG Guidelines:** https://www.w3.org/WAG/WCAG21/quickref/
- **Radix UI Primitives:** https://www.radix-ui.com/primitives

---

**Document Status:** Ready for Implementation  
**Last Updated:** August 25, 2025  
**Next Review:** Post-Phase 2 Implementation
