# Environment Variables Documentation

> **TEMPLATE:** This is a starter template. Content will be populated by the documentation updater agent after commits.

**Maintained by:** Documentation agent (automated)

This document lists all environment variables required by the application.

---

## Required Variables

### Database

<!-- Example format:
#### DATABASE_URL
**Type:** string (connection string)
**Required:** Yes
**Default:** None
**Example:** postgresql://user:pass@localhost:5432/dbname
**Description:** PostgreSQL database connection string
**Used in:** src/infrastructure/config/database.ts:15
-->

---

### Authentication

<!-- Auth-related environment variables -->

---

### External Services

<!-- Third-party service API keys and secrets -->

---

## Optional Variables

### Application

<!-- Example format:
#### NODE_ENV
**Type:** enum (development | production | test)
**Required:** No
**Default:** development
**Description:** Application environment mode
**Used in:** Multiple files
-->

---

## Environment File Templates

### .env.example
```bash
# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/dbname

# Auth
JWT_SECRET=your-secret-here

# Application
NODE_ENV=development
PORT=3000
```

### .env.test
```bash
# Test environment configuration
```

### .env.production
```bash
# DO NOT COMMIT THIS FILE
# Use secrets manager in production
```

---

## Validation

Environment variables are validated at startup.

**Validation location:** src/infrastructure/config/validate.ts (if exists)

---

## Security Notes

**NEVER commit:**
- Real JWT secrets
- Database credentials
- API keys
- Any production secrets

**ALWAYS:**
- Use `.env.example` with placeholder values
- Add `.env*` to `.gitignore` (except `.env.example`)
- Use secret management in production
- Rotate secrets regularly

---

## Changelog

| Date | Change | Variable | Author |
|------|--------|----------|--------|
| | | | |