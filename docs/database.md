# Database Schema Documentation

> **TEMPLATE:** This is a starter template. Content will be populated by the documentation updater agent after commits.

**Maintained by:** Documentation agent (automated)

This document maps all database tables, columns, relationships, and indexes.

---

## Tables

<!-- Example format:
### Users
**Table:** users
**Purpose:** Store user account information
**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PRIMARY KEY | User unique identifier |
| email | VARCHAR(255) | UNIQUE, NOT NULL | User email address |
| created_at | TIMESTAMP | DEFAULT NOW() | Account creation timestamp |

**Indexes:**
- idx_users_email (email) - Fast email lookups

**Relationships:**
- Has many: Orders (users.id → orders.user_id)
- Has many: Sessions (users.id → sessions.user_id)
-->

---

## Relationships Diagram

```
<!-- Visual representation of table relationships
Example:
users (1) ──→ (N) orders
users (1) ──→ (N) sessions
orders (N) ──→ (1) order_status
-->
```

---

## Migration History

| Version | Date | Description | File |
|---------|------|-------------|------|
| | | | |

---

## Indexes

| Table | Index Name | Columns | Purpose |
|-------|------------|---------|---------|
| | | | |

---

## Changelog

| Date | Change | Table | Author |
|------|--------|-------|--------|
| | | | |