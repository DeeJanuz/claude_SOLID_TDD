# Frontend Components & Pages Documentation

> **TEMPLATE:** This is a starter template. Content will be populated by the documentation updater agent after commits.

**Maintained by:** Documentation agent (automated)

This document maps all frontend components, pages, and UI flows to their source files.

---

## Pages

Pages are top-level route components.

<!-- Example format:
### HomePage
**Path:** src/pages/HomePage.tsx
**Purpose:** Landing page with hero section
**Type:** Page
**Props:** None (route component)
**State/Context:** None
**Dependencies:** Hero (Shared), FeatureGrid (Components)
**Used In:** Router (/)
-->

---

## Components

### Components/auth

<!-- Auth-related components documented here -->

### Components/user

<!-- User-related components documented here -->

### [Add Component Categories As Needed]

<!-- Organize by feature: dashboard, orders, admin, etc. -->

---

## Shared Components

Highly reusable UI primitives.

<!-- Example format:
### Button
**Path:** src/components/shared/Button.tsx
**Purpose:** Styled button with variants
**Type:** Presentation
**Props:**
```typescript
interface Props {
  variant?: 'primary' | 'secondary'
  onClick?: () => void
  children: React.ReactNode
}
```
**State/Context:** None
**Dependencies:** None
**Used In:** Multiple (30+ components)
-->

---

## Layouts

Layout components that wrap pages.

<!-- Layout components documented here -->

---

## State Management

### Redux Slices
```
<!-- Redux slices documented here -->
authSlice → src/store/slices/authSlice.ts (user auth state)
```

### Context Providers
```
<!-- Context providers documented here -->
AuthContext → src/context/AuthContext.tsx (authentication)
```

---

## Routing Structure

```
/                           → HomePage
<!-- Routes documented here as pages are added -->
```

---

## Changelog

| Date | Change | Component | Author |
|------|--------|-----------|--------|
| | | | |