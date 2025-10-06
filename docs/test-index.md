# Test Suite Documentation

> **TEMPLATE:** This is a starter template. Content will be populated by the documentation updater agent after commits.

**Maintained by:** Documentation agent (automated)

This document maps all test files to their corresponding source code and describes what each test covers. Use this index to avoid duplicate test creation and identify testing gaps.

---

## Unit Tests

Unit tests for individual functions, classes, and modules.

### Domain Layer Tests

<!-- Example format:
#### User.test.ts
**Path:** tests/domain/entities/User.test.ts
**Tests:** src/domain/entities/User.ts
**Coverage:**
- User creation with valid email
- Email validation rules
- User deactivation business logic
- Domain events (EmailChanged, UserDeactivated)
**Test Count:** 12 tests
**Last Updated:** 2025-09-30
-->

### Application Layer Tests

<!-- Use case and service tests documented here -->

### Infrastructure Layer Tests

<!-- Repository, adapter, and controller tests documented here -->

---

## Integration Tests

Tests that verify multiple components working together.

### API Integration Tests

<!-- Example format:
#### auth.integration.test.ts
**Path:** tests/integration/api/auth.integration.test.ts
**Tests:** Authentication flow (login, logout, token refresh)
**Dependencies:**
- AuthController
- AuthenticateUserUseCase
- JwtService
- UserRepository
**Coverage:**
- Successful login with valid credentials
- Login failure with invalid credentials
- Token refresh flow
- Logout and token invalidation
**Test Count:** 8 tests
**Last Updated:** 2025-09-30
-->

### Database Integration Tests

<!-- Database-related integration tests documented here -->

### External Service Integration Tests

<!-- Tests with external APIs/services documented here -->

---

## End-to-End (E2E) Tests

Full user flow tests from UI to database.

<!-- Example format:
#### user-registration.e2e.test.ts
**Path:** tests/e2e/user-registration.e2e.test.ts
**User Flow:** New user registration → email verification → first login
**Pages/Components Tested:**
- RegisterPage
- EmailVerificationPage
- LoginPage
**API Endpoints:** POST /api/auth/register, POST /api/auth/verify, POST /api/auth/login
**Test Count:** 5 scenarios
**Last Updated:** 2025-09-30
-->

---

## Component Tests (Frontend)

React component tests (unit + integration).

### Page Tests

<!-- Page component tests documented here -->

### Component Tests

<!-- Reusable component tests documented here -->

---

## Performance Tests

Load, stress, and performance benchmark tests.

<!-- Example format:
#### api-load.perf.test.ts
**Path:** tests/performance/api-load.perf.test.ts
**Tests:** API endpoint performance under load
**Endpoints Tested:** GET /api/users, POST /api/orders
**Load Profile:** 100 concurrent users, 1000 requests/min
**Metrics:** Response time (p95, p99), throughput, error rate
**Last Updated:** 2025-09-30
-->

---

## Security Tests

Security and vulnerability tests.

<!-- Security tests documented here -->

---

## Test Utilities & Helpers

Shared test utilities and mock factories.

| Utility | Path | Purpose |
|---------|------|---------|
| `FakeUserRepository` | tests/helpers/fakes/FakeUserRepository.ts | In-memory user repository for testing |
| `testFactory` | tests/helpers/factories/testFactory.ts | Test data factories |
| `mockEmailService` | tests/helpers/mocks/mockEmailService.ts | Email service mock |
<!-- Additional utilities documented as added -->

---

## Test Coverage Summary

**Target Coverage:** 80% overall
**Current Coverage:** (Updated by CI/CD)

| Layer | Coverage | Status |
|-------|----------|--------|
| Domain | - | ⚠️ Needs tests |
| Application | - | ⚠️ Needs tests |
| Infrastructure | - | ⚠️ Needs tests |
| Frontend | - | ⚠️ Needs tests |

---

## Testing Gaps

Areas that need test coverage (updated as gaps identified):

- [ ] Example: User deletion cascade effects
- [ ] Example: Payment retry logic edge cases
- [ ] Example: Order cancellation workflow

---

## Deprecated/Removed Tests

Tests removed or deprecated due to code changes.

<!-- Example format:
#### OldFeature.test.ts (REMOVED)
**Removed:** 2025-09-30
**Reason:** Feature removed in favor of new implementation
**Replacement Test:** NewFeature.test.ts
-->

---

## Changelog

| Date | Change | Test File | Author |
|------|--------|-----------|--------|
| | | | |
