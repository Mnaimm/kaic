# Technology Stack Document
## QuestLive - Live Q&A Platform for Events

**Document Version:** 1.0  
**Date:** August 25, 2025  
**Project:** QuestLive MVP  
**Document Type:** Technology Stack and Architecture

---

## 1. Executive Summary

### 1.1 Technology Overview
QuestLive will be built using a modern web technology stack optimized for real-time communication, scalability, and rapid development. The architecture follows a client-server model with real-time WebSocket communication for live Q&A functionality.

### 1.2 Key Technology Decisions
- **Frontend:** React.js for dynamic user interfaces
- **Backend:** Node.js for server-side JavaScript runtime
- **Database:** MySQL for relational data storage
- **Real-time Communication:** WebSocket for live updates
- **Deployment:** Ubuntu VPS for production hosting
- **Payment Processing:** Stripe integration for subscription management

---

## 2. Architecture Overview

### 2.1 System Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Database      │
│   (React.js)    │◄──►│   (Node.js)     │◄──►│   (MySQL)       │
│                 │    │   + WebSocket   │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │              ┌─────────────────┐              │
         │              │   External      │              │
         └──────────────►│   Services      │◄─────────────┘
                        │   (Stripe, etc) │
                        └─────────────────┘
```

### 2.2 Technology Stack Layers

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend** | React.js + Modern JS/CSS | User interface and client-side logic |
| **Backend** | Node.js + Express.js | API server and business logic |
| **Real-time** | WebSocket (Socket.io) | Live Q&A updates and notifications |
| **Database** | MySQL | Data persistence and storage |
| **Payment** | Stripe API | Subscription and billing management |
| **Hosting** | Ubuntu VPS | Production deployment environment |

---

## 3. Frontend Technology Stack

### 3.1 Core Framework
- **React.js (v18+)** - Component-based UI library
  - **Rationale:** Modern, widely adopted, excellent for real-time UIs
  - **Features:** Hooks, Context API, Concurrent rendering
  - **Performance:** Virtual DOM for efficient updates

### 3.2 Frontend Dependencies
```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-router-dom": "^6.8.0",
  "socket.io-client": "^4.7.0",
  "axios": "^1.3.0",
  "react-hook-form": "^7.43.0",
  "react-query": "^3.39.0",
  "@radix-ui/react-alert-dialog": "^1.0.5",
  "@radix-ui/react-button": "^1.0.3",
  "@radix-ui/react-dialog": "^1.0.5",
  "@radix-ui/react-dropdown-menu": "^2.0.6",
  "@radix-ui/react-form": "^0.0.3",
  "@radix-ui/react-label": "^2.0.2",
  "@radix-ui/react-select": "^2.0.0",
  "@radix-ui/react-toast": "^1.1.5",
  "class-variance-authority": "^0.7.0",
  "clsx": "^2.0.0",
  "tailwind-merge": "^1.14.0",
  "lucide-react": "^0.284.0"
}
```

### 3.3 Development Dependencies
```json
{
  "tailwindcss": "^3.3.0",
  "autoprefixer": "^10.4.15",
  "postcss": "^8.4.29",
  "@tailwindcss/forms": "^0.5.6",
  "@tailwindcss/typography": "^0.5.10"
}
```

### 3.3 State Management
- **React Context + Hooks** for global state
- **React Query** for server state management
- **Local State** with useState/useReducer for component-specific data

### 3.4 Styling and UI Framework
- **Tailwind CSS** for utility-first styling approach
  - **Rationale:** Rapid development, consistent design system, small bundle size
  - **Features:** JIT compilation, responsive design utilities, dark mode support
  - **Customization:** Custom design tokens and theme configuration

- **Shadcn UI** for pre-built component library
  - **Rationale:** High-quality, accessible components built on Radix UI
  - **Features:** Copy-paste components, full customization, TypeScript support
  - **Components:** Buttons, forms, dialogs, dropdowns, toasts, etc.

- **Radix UI Primitives** as the foundation for complex components
  - **Accessibility:** ARIA compliant, keyboard navigation
  - **Unstyled:** Complete control over styling with Tailwind
  - **Composable:** Build complex UI patterns

### 3.5 Design System
- **Custom Tailwind configuration** for brand colors and spacing
- **Component variants** using class-variance-authority (CVA)
- **Responsive design** with mobile-first approach
- **Dark mode support** built into the design system
- **Consistent spacing** and typography scales

### 3.5 Real-time Communication
- **Socket.io Client** for WebSocket connections
- **Event-driven architecture** for real-time updates
- **Automatic reconnection** and error handling

### 3.6 Utility Libraries
- **clsx** and **tailwind-merge** for conditional CSS classes
- **Lucide React** for consistent icon library
- **class-variance-authority** for component variant management

---

## 4. Backend Technology Stack

### 4.1 Core Runtime and Framework
- **Node.js (v18+ LTS)** - JavaScript runtime environment
  - **Rationale:** Same language as frontend, excellent for real-time apps
  - **Performance:** Event-driven, non-blocking I/O
  - **Ecosystem:** Rich npm package ecosystem

- **Express.js (v4.18+)** - Web application framework
  - **Rationale:** Lightweight, flexible, industry standard
  - **Features:** Middleware support, routing, HTTP utilities

### 4.2 Backend Dependencies
```json
{
  "express": "^4.18.0",
  "socket.io": "^4.7.0",
  "mysql2": "^3.2.0",
  "sequelize": "^6.29.0",
  "bcryptjs": "^2.4.3",
  "jsonwebtoken": "^9.0.0",
  "stripe": "^11.16.0",
  "cors": "^2.8.5",
  "helmet": "^6.1.0",
  "dotenv": "^16.0.3",
  "express-rate-limit": "^6.7.0",
  "joi": "^17.8.0"
}
```

### 4.3 Database Integration
- **Sequelize ORM** for MySQL database operations
  - **Rationale:** Robust ORM with migration support
  - **Features:** Model definitions, associations, validations
  - **Security:** SQL injection protection, parameterized queries

### 4.4 Real-time Communication
- **Socket.io (v4+)** for WebSocket implementation
  - **Features:** Room-based communication for sessions
  - **Scalability:** Redis adapter for multiple server instances
  - **Reliability:** Automatic reconnection and fallback

### 4.5 Authentication and Security
- **JSON Web Tokens (JWT)** for stateless authentication
- **bcrypt** for password hashing
- **Helmet.js** for security headers
- **CORS** configuration for cross-origin requests
- **Rate limiting** for API protection

---

## 5. Database Design

### 5.1 Database Technology
- **MySQL (v8.0+)** - Relational database management system
  - **Rationale:** ACID compliance, excellent for structured data
  - **Performance:** Optimized for read-heavy workloads
  - **Scalability:** Master-slave replication capability

### 5.2 Database Schema Overview
```sql
-- Core Tables
Users (id, email, password_hash, name, plan_type, created_at, updated_at)
Events (id, owner_id, name, description, created_at, updated_at)
Sessions (id, event_id, name, description, is_active, created_at, updated_at)
Questions (id, session_id, user_id, content, status, highlighted, created_at)
EventMembers (id, event_id, user_id, role, invited_at, joined_at)

-- Payment Tables
Subscriptions (id, user_id, stripe_subscription_id, plan_type, status)
Payments (id, user_id, stripe_payment_id, amount, status, created_at)
```

### 5.3 Database Features
- **Indexed columns** for optimal query performance
- **Foreign key constraints** for data integrity
- **Timestamps** for audit trails
- **Soft deletes** for data recovery
- **Connection pooling** for efficient resource usage

---

## 6. Real-time Architecture

### 6.1 WebSocket Implementation
- **Socket.io Server** configuration for real-time events
- **Room-based architecture** where each session is a room
- **Event-driven communication** for question updates

### 6.2 Real-time Events
```javascript
// Client to Server Events
'join-session' - User joins a session room
'submit-question' - New question submission
'moderate-question' - Question moderation action

// Server to Client Events
'question-added' - New question broadcasted
'question-updated' - Question status changed
'question-highlighted' - Question highlighted for display
'session-status-changed' - Session active/offline status
```

### 6.3 Real-time Data Flow
1. **User Action** → Client emits event
2. **Server Processing** → Validates and updates database
3. **Broadcast Update** → Sends updates to relevant room members
4. **Client Update** → UI reflects changes in real-time

---

## 7. Payment Integration

### 7.1 Payment Processor
- **Stripe API** for payment processing
  - **Rationale:** Developer-friendly, secure, feature-rich
  - **Compliance:** PCI DSS Level 1 certified
  - **Features:** Subscriptions, webhooks, customer portal

### 7.2 Payment Flow Architecture
```javascript
// Subscription Creation Flow
1. User selects paid plan
2. Frontend creates Stripe Checkout session
3. User completes payment on Stripe
4. Stripe webhook notifies backend
5. Backend updates user subscription status
6. Frontend receives confirmation and updates UI
```

### 7.3 Webhook Handling
- **Stripe webhooks** for subscription events
- **Idempotent processing** to handle duplicate events
- **Event verification** for security
- **Database synchronization** with Stripe data

---

## 8. Development Environment

### 8.1 Development Tools
- **Node.js v18+ LTS** - Runtime environment
- **npm/yarn** - Package management
- **Git** - Version control
- **VS Code** - Recommended IDE
- **Postman** - API testing
- **MySQL Workbench** - Database management

### 8.2 Development Scripts
```json
{
  "scripts": {
    "dev": "concurrently \"npm run server\" \"npm run client\"",
    "server": "nodemon server/index.js",
    "client": "react-scripts start",
    "build": "react-scripts build",
    "test": "jest",
    "migrate": "sequelize-cli db:migrate",
    "seed": "sequelize-cli db:seed:all",
    "build-css": "tailwindcss build -i ./src/input.css -o ./src/output.css --watch",
    "ui:add": "npx shadcn-ui@latest add"
  }
}
```

### 8.3 Environment Configuration
- **Development** - Local MySQL, development Stripe keys
- **Staging** - Cloud database, test Stripe keys
- **Production** - Production database, live Stripe keys

---

## 9. Production Deployment

### 9.1 Server Environment
- **Ubuntu Server 22.04 LTS** - Operating system
  - **Rationale:** Stable, secure, well-documented
  - **Support:** Long-term support with security updates
  - **Performance:** Optimized for server workloads

### 9.2 VPS Configuration
- **Minimum Requirements:**
  - 2 CPU cores
  - 4GB RAM
  - 40GB SSD storage
  - 1TB bandwidth

- **Recommended for Production:**
  - 4 CPU cores
  - 8GB RAM
  - 80GB SSD storage
  - Unlimited bandwidth

### 9.3 Server Setup
```bash
# System Updates
sudo apt update && sudo apt upgrade -y

# Node.js Installation
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# MySQL Installation
sudo apt install mysql-server -y
sudo mysql_secure_installation

# Nginx (Reverse Proxy)
sudo apt install nginx -y

# SSL Certificate (Let's Encrypt)
sudo apt install certbot python3-certbot-nginx -y

# Process Manager
sudo npm install -g pm2
```

### 9.4 Application Deployment
- **PM2** for process management and auto-restart
- **Nginx** as reverse proxy and static file server
- **Let's Encrypt** for SSL/TLS certificates
- **Automated deployment** with Git hooks or CI/CD

---

## 10. Security Implementation

### 10.1 Application Security
- **HTTPS enforcement** for all communications
- **JWT token** authentication with refresh tokens
- **Input validation** using Joi schemas
- **SQL injection protection** via Sequelize ORM
- **XSS protection** with proper sanitization
- **CSRF protection** for state-changing operations

### 10.2 Server Security
- **Firewall configuration** (UFW) to restrict ports
- **SSH key authentication** instead of passwords
- **Regular security updates** and patching
- **Fail2ban** for intrusion prevention
- **Database access restriction** to application only

### 10.3 Payment Security
- **PCI DSS compliance** through Stripe
- **No storage** of sensitive payment data
- **Webhook signature verification**
- **Secure API key management**

---

## 11. Performance Optimization

### 11.1 Frontend Optimization
- **Code splitting** with React.lazy()
- **Bundle optimization** with Webpack
- **Tailwind CSS purging** to remove unused styles
- **Component lazy loading** for better performance
- **Shadcn UI tree-shaking** to include only used components
- **Image optimization** and lazy loading
- **Service Worker** for caching (future enhancement)
- **CDN** for static assets (future enhancement)

### 11.2 Backend Optimization
- **Database indexing** for frequently queried columns
- **Connection pooling** for database efficiency
- **Redis caching** for session data (future enhancement)
- **Compression** with gzip middleware
- **API response caching** where appropriate

### 11.3 Real-time Optimization
- **Room-based broadcasting** to minimize unnecessary updates
- **Event throttling** to prevent spam
- **Connection management** for optimal resource usage
- **Graceful degradation** when WebSocket unavailable

---

## 12. Monitoring and Logging

### 12.1 Application Monitoring
- **PM2 monitoring** for process health
- **Custom logging** with Winston or similar
- **Error tracking** with structured error handling
- **Performance monitoring** for critical paths

### 12.2 Database Monitoring
- **MySQL slow query log** for optimization
- **Connection pool monitoring**
- **Database performance metrics**
- **Backup verification** and restoration testing

### 12.3 Infrastructure Monitoring
- **Server resource monitoring** (CPU, memory, disk)
- **Network monitoring** for connectivity issues
- **SSL certificate expiration tracking**
- **Uptime monitoring** with external services

---

## 13. Development Workflow

### 13.1 Version Control
- **Git** with feature branch workflow
- **GitHub/GitLab** for repository hosting
- **Conventional commits** for clear history
- **Pull request** reviews before merging

### 13.2 Testing Strategy
- **Jest** for unit testing
- **React Testing Library** for component testing
- **Supertest** for API endpoint testing
- **Socket.io testing** for real-time functionality

### 13.3 Deployment Pipeline
1. **Development** → Local testing and development
2. **Staging** → Integration testing and client review
3. **Production** → Live deployment with monitoring

---

## 14. Scalability Considerations

### 14.1 Horizontal Scaling
- **Load balancer** (Nginx or HAProxy) for multiple app instances
- **Redis** for session storage and Socket.io scaling
- **Database replication** for read scaling
- **Microservices** architecture consideration for future

### 14.2 Vertical Scaling
- **VPS upgrade** path for increased resources
- **Database optimization** before hardware upgrades
- **Application profiling** to identify bottlenecks
- **Caching layers** to reduce database load

### 14.3 Future Architecture
- **Container deployment** with Docker
- **Kubernetes** for orchestration (if needed)
- **Cloud migration** path (AWS, GCP, Azure)
- **Serverless functions** for specific features

---

## 15. Third-party Services

### 15.1 Required Services
- **Stripe** - Payment processing and subscription management
- **Email Service** - SendGrid, Mailgun, or similar for transactional emails
- **SSL Certificate** - Let's Encrypt for free SSL/TLS

### 15.2 Optional Services (Future)
- **CDN** - CloudFlare for global content delivery
- **Monitoring** - DataDog, New Relic for advanced monitoring
- **Error Tracking** - Sentry for error monitoring and alerting
- **Analytics** - Google Analytics for user behavior insights

---

## 16. Cost Estimation

### 16.1 Infrastructure Costs (Monthly)
- **VPS Hosting:** $20-50 (depending on specs)
- **Domain Name:** $10-15 (annual)
- **SSL Certificate:** $0 (Let's Encrypt)
- **Email Service:** $0-20 (based on volume)

### 16.2 Development Tools
- **Stripe:** 2.9% + 30¢ per transaction
- **Development Tools:** Mostly free/open source
- **Monitoring:** $0-50 (depending on service level)

### 16.3 Scaling Costs
- **Additional VPS:** Linear scaling with traffic
- **Database scaling:** Master-slave replication costs
- **CDN:** Pay-per-use model

---

## 17. Risk Assessment

### 17.1 Technical Risks
- **Single point of failure** with single VPS deployment
- **Database performance** under high concurrent load
- **WebSocket connection** stability and scaling
- **Payment processing** reliability and error handling

### 17.2 Mitigation Strategies
- **Regular backups** and disaster recovery plan
- **Performance monitoring** and alerting
- **Graceful degradation** for failed services
- **Comprehensive error handling** and logging

---

## 18. Implementation Timeline

### 18.1 Phase 1: Core Infrastructure (Week 1-2)
- Set up development environment
- Initialize React project with Tailwind CSS and Shadcn UI
- Configure Node.js server with Express
- Configure MySQL database and Sequelize
- Implement basic authentication system
- Set up design system and component library

### 18.2 Phase 2: Core Features (Week 3-4)
- Develop event and session management UI with Shadcn components
- Implement WebSocket communication
- Build Q&A functionality with real-time updates
- Create screen display interface with responsive design
- Implement question moderation interface

### 18.3 Phase 3: Payment Integration (Week 5-6)
- Integrate Stripe payment processing
- Implement subscription management
- Build billing and account management
- Test payment flows thoroughly

### 18.4 Phase 4: Deployment and Testing (Week 7-8)
- Set up production VPS environment
- Deploy application with proper security
- Comprehensive testing and bug fixes
- Performance optimization and monitoring

---

## 19. Documentation Requirements

### 19.1 Technical Documentation
- **API documentation** with endpoint specifications
- **Database schema** documentation
- **Deployment guide** for production setup
- **Development setup** instructions

### 19.2 User Documentation
- **User guides** for different user roles
- **FAQ** for common questions
- **Troubleshooting guide** for common issues
- **Feature documentation** with screenshots

---

## 20. Conclusion

The selected technology stack provides a solid foundation for building QuestLive MVP with the following advantages:

- **Rapid Development:** JavaScript across the stack
- **Real-time Capability:** Native WebSocket support
- **Scalability:** Proven technologies that scale well
- **Cost-Effective:** Open-source tools with affordable hosting
- **Maintainability:** Well-documented, widely-adopted technologies
- **Security:** Industry-standard security practices

This technology stack supports all requirements outlined in the PRD while maintaining flexibility for future enhancements and scaling.

---

## 21. Appendices

### 21.1 Useful Commands
```bash
# Development
npm run dev                    # Start development servers
npm run test                   # Run test suite
npm run build                  # Build for production

# Database
npm run migrate               # Run database migrations
npm run seed                  # Seed database with test data

# Deployment
pm2 start ecosystem.config.js # Start production processes
pm2 logs                      # View application logs
pm2 restart all               # Restart all processes
```

### 21.2 Configuration Examples
```javascript
// Tailwind CSS Configuration
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
    "./components/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
      },
    },
  },
  plugins: [require("@tailwindcss/forms"), require("@tailwindcss/typography")],
}

// Database Configuration
const config = {
  development: {
    username: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    host: process.env.DB_HOST,
    dialect: 'mysql',
    pool: {
      max: 10,
      min: 0,
      acquire: 30000,
      idle: 10000
    }
  }
};

// Shadcn UI Component Example
import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card"

export function QuestionForm() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Ask a Question</CardTitle>
      </CardHeader>
      <CardContent className="space-y-4">
        <Input placeholder="Type your question here..." />
        <Button type="submit" className="w-full">Submit Question</Button>
      </CardContent>
    </Card>
  )
}
```

### 21.3 Environment Variables
```bash
# Application
NODE_ENV=production
PORT=3000
JWT_SECRET=your_jwt_secret

# Database
DB_HOST=localhost
DB_NAME=questlive
DB_USER=questlive_user
DB_PASSWORD=secure_password

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email
EMAIL_SERVICE_API_KEY=your_email_service_key
```

---

**Document Status:** Ready for Implementation  
**Last Updated:** August 25, 2025  
**Next Review:** Post-MVP Launch
