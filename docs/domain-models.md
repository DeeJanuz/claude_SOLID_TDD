# Domain Models Documentation

> **TEMPLATE:** This is a starter template. Content will be populated by the documentation updater agent after commits.

**Maintained by:** Documentation agent (automated)

This document maps domain layer entities, value objects, aggregates, and domain services.

---

## Entities

Entities have unique identity and lifecycle.

<!-- Example format:
### User
**Path:** src/domain/entities/User.ts
**Aggregate Root:** Yes
**Identity:** UserId (UUID)
**Properties:**
- email: Email (value object)
- name: string
- createdAt: Date

**Methods:**
- changeEmail(email: Email): Result<void> - Change user email with validation
- deactivate(): void - Deactivate user account

**Business Rules:**
- Email must be unique across system
- Cannot deactivate user with active orders

**Domain Events:**
- UserRegistered
- EmailChanged
- UserDeactivated
-->

---

## Value Objects

Value objects are immutable and defined by their attributes.

<!-- Example format:
### Email
**Path:** src/domain/value-objects/Email.ts
**Properties:** value (string)
**Validation:**
- Must match email regex pattern
- Maximum 255 characters

**Methods:**
- static create(value: string): Result<Email> - Factory with validation
- equals(other: Email): boolean - Value equality
-->

---

## Aggregates

Aggregates are consistency boundaries.

<!-- Example format:
### Order (Aggregate Root)
**Path:** src/domain/aggregates/Order/
**Root Entity:** Order
**Child Entities:** OrderItem
**Value Objects:** Money, OrderStatus

**Invariants:**
- Order total must equal sum of items
- Cannot modify order after shipped
- Must have at least one item

**Methods:**
- addItem(item: OrderItem): Result<void>
- removeItem(itemId: string): Result<void>
- ship(): Result<void>
-->

---

## Domain Services

Domain services contain domain logic that doesn't belong to a single entity.

<!-- Example format:
### PricingService
**Path:** src/domain/services/PricingService.ts
**Purpose:** Calculate prices with discounts and taxes
**Methods:**
- calculateTotal(items: OrderItem[], discountCode?: string): Money
- applyDiscount(amount: Money, code: string): Money
-->

---

## Domain Events

| Event Name | Triggered By | Payload | Subscribers |
|------------|--------------|---------|-------------|
| | | | |

---

## Changelog

| Date | Change | Model | Author |
|------|--------|-------|--------|
| | | | |