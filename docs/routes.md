# API Routes Documentation

> **TEMPLATE:** This is a starter template. Content will be populated by the documentation updater agent after commits.

**Maintained by:** Documentation agent (automated)

This document maps all API routes to their handlers, middleware, and business logic.

---

## Routes

### Authentication Routes

<!-- Example format:
#### POST /api/auth/login
**Handler:** src/infrastructure/http/controllers/AuthController.ts:42
**Purpose:** Authenticate existing user
**Auth:** Public
**Middleware:** validateLogin, rateLimiter
**Use Case:** src/application/use-cases/AuthenticateUserUseCase.ts
**Request:** { "email": "string", "password": "string" }
**Response:** { "token": "jwt", "expiresAt": "ISO8601" }
-->

### User Routes

<!-- User-related endpoints will be documented here -->

### [Add Route Categories As Needed]

<!-- Organize routes by domain/feature (orders, products, admin, etc.) -->

---

## Middleware Reference

| Middleware Name | Purpose | Applied To |
|-----------------|---------|------------|
| `authenticate` | Verify JWT token | All protected routes |
| `cors` | Handle CORS headers | All routes |
| `errorHandler` | Global error handling | All routes (final) |
<!-- Additional middleware documented as added -->

---

## Deprecated Routes

<!-- Removed routes moved here with deprecation date and reason
Example:
### POST /api/old-endpoint (DEPRECATED)
**Deprecated:** 2025-09-30
**Reason:** Consolidated under new endpoint
**Migration:** Use POST /api/new-endpoint
**Remove After:** 2025-12-30
-->

---

## Changelog

| Date | Change | Route | Author |
|------|--------|-------|--------|
| | | | |