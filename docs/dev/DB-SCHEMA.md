# Database Schema Documentation
## QuestLive - Live Q&A Platform for Events

**Document Version:** 1.0  
**Date:** August 25, 2025  
**Project:** QuestLive MVP  
**Document Type:** Database Schema and Data Models

---

## 1. Executive Summary

### 1.1 Database Overview
The QuestLive database is designed to support a real-time Q&A platform with user management, event organization, session handling, question moderation, and subscription billing. The schema follows normalized database design principles while optimizing for read-heavy workloads typical in live event scenarios.

### 1.2 Database Technology
- **Database:** MySQL 8.0+
- **ORM:** Sequelize for Node.js
- **Character Set:** utf8mb4 for full Unicode support
- **Collation:** utf8mb4_unicode_ci for proper sorting
- **Engine:** InnoDB for ACID compliance and foreign key support

---

## 2. Database Architecture

### 2.1 Schema Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│     Users       │    │     Events      │    │   Sessions      │
│                 │◄──►│                 │◄──►│                 │
│ - Authentication│    │ - Organization  │    │ - Q&A Management│
│ - Billing Info  │    │ - Team Management│   │ - Real-time     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │              ┌─────────────────┐              │
         │              │   Questions     │              │
         └──────────────►│                 │◄─────────────┘
                        │ - Content       │
                        │ - Moderation    │
                        │ - Status        │
                        └─────────────────┘
```

### 2.2 Entity Relationships
- **Users** can own multiple **Events**
- **Events** can have multiple **Team Members**
- **Events** can contain multiple **Sessions**
- **Sessions** can have multiple **Questions**
- **Users** can submit multiple **Questions**
- **Users** can have **Subscriptions** and **Payments**

---

## 3. Core Tables

### 3.1 Users Table
Primary table for user authentication and profile management.

```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    organization VARCHAR(255) NULL,
    plan_type ENUM('free', 'paid') NOT NULL DEFAULT 'free',
    email_verified BOOLEAN NOT NULL DEFAULT FALSE,
    email_verified_at TIMESTAMP NULL,
    stripe_customer_id VARCHAR(255) NULL UNIQUE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    last_login_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX idx_email (email),
    INDEX idx_plan_type (plan_type),
    INDEX idx_stripe_customer_id (stripe_customer_id),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Field Descriptions:**
- `id`: Primary key, auto-incrementing user identifier
- `email`: User's email address, used for authentication
- `password_hash`: bcrypt hashed password
- `name`: User's display name
- `organization`: Optional organization/company name
- `plan_type`: Current subscription plan (free/paid)
- `email_verified`: Email verification status
- `stripe_customer_id`: Stripe customer reference for billing
- `is_active`: Account status (for soft deletion)

### 3.2 Events Table
Represents conferences or gatherings that contain multiple sessions.

```sql
CREATE TABLE events (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    owner_id BIGINT UNSIGNED NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NULL,
    slug VARCHAR(255) NOT NULL UNIQUE,
    is_default BOOLEAN NOT NULL DEFAULT FALSE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    settings JSON NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (owner_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_owner_id (owner_id),
    INDEX idx_slug (slug),
    INDEX idx_is_default (is_default),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Field Descriptions:**
- `id`: Primary key, auto-incrementing event identifier
- `owner_id`: Reference to the user who owns this event
- `name`: Event name/title
- `description`: Optional event description
- `slug`: URL-friendly unique identifier
- `is_default`: Marks the user's default event (cannot be deleted)
- `settings`: JSON field for event-specific configurations

### 3.3 Event Members Table
Manages team members who can collaborate on events.

```sql
CREATE TABLE event_members (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    event_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    role ENUM('owner', 'member') NOT NULL DEFAULT 'member',
    invited_by BIGINT UNSIGNED NULL,
    invited_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    joined_at TIMESTAMP NULL,
    status ENUM('pending', 'accepted', 'declined') NOT NULL DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (invited_by) REFERENCES users(id) ON DELETE SET NULL,
    UNIQUE KEY unique_event_user (event_id, user_id),
    INDEX idx_event_id (event_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Field Descriptions:**
- `role`: Member's role within the event (owner/member)
- `invited_by`: Reference to user who sent the invitation
- `status`: Invitation status (pending/accepted/declined)

### 3.4 Sessions Table
Individual Q&A sessions within events.

```sql
CREATE TABLE sessions (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    event_id BIGINT UNSIGNED NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NULL,
    slug VARCHAR(255) NOT NULL,
    join_code VARCHAR(8) NOT NULL UNIQUE,
    is_active BOOLEAN NOT NULL DEFAULT FALSE,
    allow_anonymous BOOLEAN NOT NULL DEFAULT TRUE,
    moderation_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    max_questions_per_user INT UNSIGNED NULL,
    started_at TIMESTAMP NULL,
    ended_at TIMESTAMP NULL,
    settings JSON NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (event_id) REFERENCES events(id) ON DELETE CASCADE,
    UNIQUE KEY unique_event_slug (event_id, slug),
    INDEX idx_event_id (event_id),
    INDEX idx_join_code (join_code),
    INDEX idx_is_active (is_active),
    INDEX idx_started_at (started_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Field Descriptions:**
- `join_code`: Unique 8-character code for easy session access
- `is_active`: Whether users can submit new questions
- `allow_anonymous`: Whether guest users can participate
- `moderation_enabled`: Whether questions require approval
- `max_questions_per_user`: Optional limit on questions per participant

### 3.5 Questions Table
Individual questions submitted during sessions.

```sql
CREATE TABLE questions (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    session_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NULL,
    author_name VARCHAR(255) NULL,
    author_type ENUM('registered', 'guest') NOT NULL DEFAULT 'guest',
    content TEXT NOT NULL,
    status ENUM('pending', 'approved', 'answered', 'hidden', 'deleted') NOT NULL DEFAULT 'pending',
    is_highlighted BOOLEAN NOT NULL DEFAULT FALSE,
    priority_order INT UNSIGNED NULL,
    moderated_by BIGINT UNSIGNED NULL,
    moderated_at TIMESTAMP NULL,
    answered_at TIMESTAMP NULL,
    upvotes INT UNSIGNED NOT NULL DEFAULT 0,
    metadata JSON NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (moderated_by) REFERENCES users(id) ON DELETE SET NULL,
    INDEX idx_session_id (session_id),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status),
    INDEX idx_is_highlighted (is_highlighted),
    INDEX idx_created_at (created_at),
    INDEX idx_priority_order (priority_order),
    FULLTEXT idx_content (content)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Field Descriptions:**
- `author_name`: Display name for guest users or override for registered users
- `author_type`: Whether submitted by registered user or guest
- `status`: Question moderation status
- `is_highlighted`: Whether question is currently featured on screen display
- `priority_order`: Manual ordering for question display
- `upvotes`: Community voting (future feature placeholder)

---

## 4. Billing and Subscription Tables

### 4.1 Subscriptions Table
Manages user subscription plans and billing cycles.

```sql
CREATE TABLE subscriptions (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    stripe_subscription_id VARCHAR(255) NOT NULL UNIQUE,
    plan_type ENUM('free', 'paid') NOT NULL,
    status ENUM('active', 'canceled', 'past_due', 'unpaid', 'trialing') NOT NULL,
    current_period_start TIMESTAMP NOT NULL,
    current_period_end TIMESTAMP NOT NULL,
    trial_start TIMESTAMP NULL,
    trial_end TIMESTAMP NULL,
    canceled_at TIMESTAMP NULL,
    ended_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_stripe_subscription_id (stripe_subscription_id),
    INDEX idx_status (status),
    INDEX idx_current_period_end (current_period_end)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 4.2 Payments Table
Records all payment transactions for auditing and reporting.

```sql
CREATE TABLE payments (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    subscription_id BIGINT UNSIGNED NULL,
    stripe_payment_intent_id VARCHAR(255) NOT NULL UNIQUE,
    stripe_invoice_id VARCHAR(255) NULL,
    amount INT UNSIGNED NOT NULL COMMENT 'Amount in cents',
    currency VARCHAR(3) NOT NULL DEFAULT 'USD',
    status ENUM('pending', 'succeeded', 'failed', 'canceled', 'refunded') NOT NULL,
    payment_method VARCHAR(50) NULL,
    failure_reason TEXT NULL,
    refunded_amount INT UNSIGNED NULL COMMENT 'Refunded amount in cents',
    processed_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (subscription_id) REFERENCES subscriptions(id) ON DELETE SET NULL,
    INDEX idx_user_id (user_id),
    INDEX idx_subscription_id (subscription_id),
    INDEX idx_stripe_payment_intent_id (stripe_payment_intent_id),
    INDEX idx_status (status),
    INDEX idx_processed_at (processed_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 5. Audit and Logging Tables

### 5.1 Session Analytics Table
Tracks session-level metrics and analytics.

```sql
CREATE TABLE session_analytics (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    session_id BIGINT UNSIGNED NOT NULL,
    total_participants INT UNSIGNED NOT NULL DEFAULT 0,
    total_questions INT UNSIGNED NOT NULL DEFAULT 0,
    total_anonymous_questions INT UNSIGNED NOT NULL DEFAULT 0,
    total_registered_questions INT UNSIGNED NOT NULL DEFAULT 0,
    questions_answered INT UNSIGNED NOT NULL DEFAULT 0,
    questions_hidden INT UNSIGNED NOT NULL DEFAULT 0,
    peak_concurrent_users INT UNSIGNED NOT NULL DEFAULT 0,
    average_session_duration INT UNSIGNED NULL COMMENT 'Duration in seconds',
    date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE CASCADE,
    UNIQUE KEY unique_session_date (session_id, date),
    INDEX idx_session_id (session_id),
    INDEX idx_date (date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 5.2 User Activity Log Table
Tracks important user actions for auditing and analytics.

```sql
CREATE TABLE user_activity_logs (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NULL,
    session_id BIGINT UNSIGNED NULL,
    action VARCHAR(100) NOT NULL,
    details JSON NULL,
    ip_address VARCHAR(45) NULL,
    user_agent TEXT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE SET NULL,
    FOREIGN KEY (session_id) REFERENCES sessions(id) ON DELETE SET NULL,
    INDEX idx_user_id (user_id),
    INDEX idx_session_id (session_id),
    INDEX idx_action (action),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

---

## 6. Data Relationships and Constraints

### 6.1 Foreign Key Relationships
```sql
-- User to Events (One-to-Many)
users.id → events.owner_id

-- Event to Sessions (One-to-Many)
events.id → sessions.event_id

-- Session to Questions (One-to-Many)
sessions.id → questions.session_id

-- User to Questions (One-to-Many, nullable for guest questions)
users.id → questions.user_id

-- Event Team Members (Many-to-Many through event_members)
events.id → event_members.event_id
users.id → event_members.user_id

-- User Subscriptions (One-to-Many)
users.id → subscriptions.user_id

-- Subscription Payments (One-to-Many)
subscriptions.id → payments.subscription_id
```

### 6.2 Business Rules and Constraints
1. **Default Event Rule:** Each user must have exactly one default event
2. **Session Join Code:** Must be unique across all sessions
3. **Highlighted Questions:** Only one question per session can be highlighted at a time
4. **Team Membership:** Users cannot be duplicate members of the same event
5. **Subscription Integrity:** Active subscriptions must have valid Stripe references

---

## 7. Indexes and Performance Optimization

### 7.1 Primary Indexes
- **Primary Keys:** All tables have auto-incrementing BIGINT primary keys
- **Foreign Keys:** All foreign key columns are indexed
- **Unique Constraints:** Email addresses, join codes, Stripe IDs

### 7.2 Performance Indexes
```sql
-- Questions table - Real-time queries
CREATE INDEX idx_session_status_created ON questions(session_id, status, created_at);
CREATE INDEX idx_session_highlighted ON questions(session_id, is_highlighted);

-- Sessions table - Active session lookups
CREATE INDEX idx_event_active ON sessions(event_id, is_active);

-- User activity - Recent activity queries
CREATE INDEX idx_user_recent_activity ON user_activity_logs(user_id, created_at DESC);

-- Analytics - Reporting queries
CREATE INDEX idx_analytics_date_range ON session_analytics(date, session_id);
```

### 7.3 Query Optimization Guidelines
- **Real-time Queries:** Optimized for session-based question retrieval
- **Pagination:** Use LIMIT/OFFSET with consistent ordering
- **Full-text Search:** Questions content indexed for search functionality
- **Date Range Queries:** Optimized for analytics and reporting

---

## 8. Data Types and Storage

### 8.1 Character Encoding
- **Character Set:** utf8mb4 for full Unicode support (including emojis)
- **Collation:** utf8mb4_unicode_ci for proper multilingual sorting
- **Text Fields:** Support for up to 65,535 characters in question content

### 8.2 JSON Storage
- **Settings Fields:** Event and session configurations
- **Metadata Fields:** Extensible data storage for future features
- **Activity Details:** Structured logging data

### 8.3 Timestamp Handling
- **UTC Storage:** All timestamps stored in UTC
- **Automatic Updates:** `updated_at` fields auto-update on row changes
- **Timezone Conversion:** Handle timezone conversion in application layer

---

## 9. Security Considerations

### 9.1 Data Protection
- **Password Security:** bcrypt hashing with appropriate salt rounds
- **Sensitive Data:** No storage of raw payment information
- **Soft Deletes:** Use `is_active` flags instead of hard deletes where appropriate
- **Data Encryption:** Consider encrypting sensitive fields at rest

### 9.2 Access Control
- **Row-Level Security:** Implement in application layer
- **Database Users:** Separate database users for different application components
- **Connection Limits:** Configure appropriate connection pooling

### 9.3 Input Validation
- **SQL Injection Prevention:** Use parameterized queries via Sequelize ORM
- **Data Validation:** Enforce data integrity at database and application levels
- **Content Sanitization:** Handle user-generated content appropriately

---

## 10. Backup and Recovery

### 10.1 Backup Strategy
- **Full Backups:** Daily full database backups
- **Incremental Backups:** Hourly transaction log backups
- **Point-in-Time Recovery:** Maintain transaction logs for recovery
- **Backup Testing:** Regular restoration testing

### 10.2 Data Retention
- **User Data:** Retain indefinitely unless user requests deletion
- **Session Data:** Retain for analytics (configurable retention period)
- **Payment Data:** Retain for legal/tax requirements (7+ years)
- **Activity Logs:** Purge after 1-2 years for performance

---

## 11. Migration Scripts

### 11.1 Initial Schema Creation
```sql
-- Create database
CREATE DATABASE questlive 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

-- Create application user
CREATE USER 'questlive_app'@'localhost' IDENTIFIED BY 'secure_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON questlive.* TO 'questlive_app'@'localhost';
FLUSH PRIVILEGES;
```

### 11.2 Sequelize Migration Example
```javascript
// migrations/001-create-users-table.js
module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.createTable('users', {
      id: {
        type: Sequelize.BIGINT.UNSIGNED,
        autoIncrement: true,
        primaryKey: true
      },
      email: {
        type: Sequelize.STRING(255),
        allowNull: false,
        unique: true
      },
      password_hash: {
        type: Sequelize.STRING(255),
        allowNull: false
      },
      name: {
        type: Sequelize.STRING(255),
        allowNull: false
      },
      plan_type: {
        type: Sequelize.ENUM('free', 'paid'),
        defaultValue: 'free',
        allowNull: false
      },
      created_at: {
        type: Sequelize.DATE,
        defaultValue: Sequelize.literal('CURRENT_TIMESTAMP')
      },
      updated_at: {
        type: Sequelize.DATE,
        defaultValue: Sequelize.literal('CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP')
      }
    });

    await queryInterface.addIndex('users', ['email']);
    await queryInterface.addIndex('users', ['plan_type']);
  },

  down: async (queryInterface, Sequelize) => {
    await queryInterface.dropTable('users');
  }
};
```

---

## 12. Sample Data and Seeding

### 12.1 Development Seed Data
```sql
-- Sample Users
INSERT INTO users (email, password_hash, name, plan_type) VALUES
('admin@questlive.com', '$2b$10$hash...', 'Admin User', 'paid'),
('demo@questlive.com', '$2b$10$hash...', 'Demo User', 'free'),
('speaker@questlive.com', '$2b$10$hash...', 'Speaker User', 'paid');

-- Sample Events
INSERT INTO events (owner_id, name, description, slug, is_default) VALUES
(1, 'Tech Conference 2025', 'Annual technology conference', 'tech-conf-2025', false),
(2, 'Demo Event', 'Default demo event', 'demo-event', true);

-- Sample Sessions
INSERT INTO sessions (event_id, name, slug, join_code, is_active) VALUES
(1, 'Keynote Session', 'keynote', 'KEYNOTE1', true),
(1, 'Panel Discussion', 'panel', 'PANEL001', false);

-- Sample Questions
INSERT INTO questions (session_id, author_name, author_type, content, status) VALUES
(1, 'Anonymous User', 'guest', 'What are the latest trends in AI?', 'approved'),
(1, 'Tech Enthusiast', 'guest', 'How do you see the future of remote work?', 'pending');
```

---

## 13. Database Monitoring

### 13.1 Key Metrics to Monitor
- **Connection Pool Usage:** Monitor active/idle connections
- **Query Performance:** Slow query log analysis
- **Table Growth:** Monitor table sizes and growth rates
- **Index Usage:** Identify unused or missing indexes
- **Replication Lag:** If using master-slave setup

### 13.2 Performance Queries
```sql
-- Find slow queries
SELECT query_time, lock_time, rows_sent, rows_examined, sql_text
FROM mysql.slow_log
WHERE start_time > DATE_SUB(NOW(), INTERVAL 1 DAY)
ORDER BY query_time DESC;

-- Check table sizes
SELECT 
    table_name,
    ROUND(((data_length + index_length) / 1024 / 1024), 2) AS 'Size (MB)'
FROM information_schema.tables
WHERE table_schema = 'questlive'
ORDER BY (data_length + index_length) DESC;

-- Monitor index usage
SELECT 
    object_name,
    index_name,
    count_read,
    count_write,
    count_fetch,
    count_insert,
    count_update,
    count_delete
FROM performance_schema.table_io_waits_summary_by_index_usage
WHERE object_schema = 'questlive';
```

---

## 14. Future Schema Enhancements

### 14.1 Planned Features (Post-MVP)
- **Question Voting:** Add upvote/downvote functionality
- **Question Categories:** Categorization and tagging system
- **Advanced Analytics:** Detailed reporting tables
- **File Attachments:** Support for images and documents in questions
- **Multi-language Support:** Localization tables

### 14.2 Scalability Considerations
- **Partitioning:** Consider partitioning large tables by date
- **Read Replicas:** Set up read-only replicas for analytics
- **Sharding:** Plan for horizontal scaling if needed
- **Archiving:** Move old data to separate archive tables

---

## 15. Conclusion

This database schema provides a solid foundation for the QuestLive MVP while maintaining flexibility for future enhancements. The design prioritizes:

- **Data Integrity:** Proper foreign key relationships and constraints
- **Performance:** Strategic indexing for real-time queries
- **Scalability:** Structure that supports growth
- **Security:** Best practices for sensitive data handling
- **Maintainability:** Clear naming conventions and documentation

The schema supports all features outlined in the PRD while providing room for future expansion and optimization.

---

## 16. Appendices

### 16.1 Entity Relationship Diagram
```
Users ||--o{ Events : owns
Users ||--o{ EventMembers : participates
Events ||--o{ EventMembers : has
Events ||--o{ Sessions : contains
Sessions ||--o{ Questions : receives
Users ||--o{ Questions : submits
Users ||--o{ Subscriptions : has
Subscriptions ||--o{ Payments : generates
```

### 16.2 Table Size Estimates (1 Year)
- **Users:** ~10,000 rows, ~2MB
- **Events:** ~50,000 rows, ~10MB
- **Sessions:** ~200,000 rows, ~40MB
- **Questions:** ~2,000,000 rows, ~500MB
- **Payments:** ~50,000 rows, ~10MB
- **Activity Logs:** ~5,000,000 rows, ~2GB

**Total Estimated Size:** ~3GB (first year)

---

**Document Status:** Ready for Implementation  
**Last Updated:** August 25, 2025  
**Next Review:** Post-MVP Launch for Performance Analysis
