# Documentation Maintenance - Compact Reference

## Trigger
After commit → Analyze diff → Update relevant docs

---

## Decision Tree: What to Update

```
git diff HEAD~1 --name-only shows:
│
├─ src/infrastructure/http/routes/* OR controllers/*
│  → docs/routes.md
│
├─ src/pages/* OR src/components/*
│  → docs/frontend.md
│
├─ migrations/* OR schema.prisma OR db/schema/*
│  → docs/database.md
│
├─ src/domain/entities/* OR value-objects/* OR aggregates/* OR services/*
│  → docs/domain-models.md
│
├─ src/infrastructure/config/* OR new process.env.* references
│  → docs/environment.md
│
├─ src/adapters/* with external SDK imports
│  → docs/integrations.md
│
├─ .github/workflows/* OR Dockerfile OR infrastructure/* OR scripts/*deploy*
│  → docs/deployment.md
│
├─ tests/* OR test/* OR **/*.test.* OR **/*.spec.*
│  → docs/test-index.md
│
└─ docs/architecture-decisions.md
   → NEVER auto-update (manual only)
```

---

## Quick Search Commands by Doc Type

### Routes
```bash
grep -r "router\.\(get\|post\|put\|patch\|delete\)" src/infrastructure/
grep -n "functionName" src/path/to/controller.ts  # Get line number
grep -r "new.*UseCase" src/infrastructure/http/controllers/
```

### Frontend
```bash
find src/pages -name "*.tsx" -o -name "*.jsx"
grep "^import.*from" src/components/path/Component.tsx  # Dependencies
grep -r "import.*ComponentName" src/  # Find parents (used in)
grep -r "useSelector\|useState\|useContext" src/components/path/  # State
```

### Database
```bash
find migrations/ -name "*.sql" -o -name "*.js"
find . -name "schema.prisma"
grep -r "REFERENCES\|FOREIGN KEY" migrations/  # Find relationships
```

### Domain Models
```bash
find src/domain/entities -name "*.ts"
find src/domain/value-objects -name "*.ts"
grep -r "emitEvent\|DomainEvent" src/domain/  # Domain events
grep -r "Result.fail\|throw.*Error" src/domain/entities/  # Business rules
```

### Environment
```bash
grep -rn "process\.env\." src/  # All env var references
grep -rn "throw.*required" src/infrastructure/config/  # Required vars
```

### Integrations
```bash
grep -r "^import.*from ['\"]" src/adapters/ | grep -v "^@/"  # External SDKs
grep -rn "process\.env\..*API_KEY\|.*SECRET" src/
cat package.json | grep -A 50 "dependencies"  # SDK versions
```

### Deployment
```bash
find .github/workflows -name "*.yml"
find . -name "Dockerfile" -o -name "docker-compose*.yml"
find infrastructure/ -name "*.tf" -o -name "*.yaml"
find scripts/ -name "*deploy*" -o -name "*rollback*"
```

### Tests
```bash
find tests/ -name "*.test.*" -o -name "*.spec.*"  # All test files
find tests/domain -name "*.test.ts"  # Unit tests by layer
find tests/integration -name "*.test.ts"  # Integration tests
find tests/e2e -name "*.test.ts"  # E2E tests
grep -c "^\s*it(\|^\s*test(" tests/path/file.test.ts  # Count tests
grep "^import.*from.*src/" tests/path/file.test.ts  # What it tests
```

---

## Entry Format Templates

### Routes
```markdown
#### [METHOD] [PATH]
**Handler:** src/path/file.ts:lineNumber
**Purpose:** Brief description
**Auth:** Public | Authenticated | Admin
**Middleware:** list, in, order
**Use Case:** src/application/use-cases/UseCaseName.ts
**Request:** { brief structure }
**Response:** { brief structure }
```

### Frontend Components
```markdown
### ComponentName
**Path:** src/components/path/Component.tsx
**Type:** Page | Container | Presentation
**Props:**
\`\`\`typescript
interface Props { ... }
\`\`\`
**State/Context:** useState | Redux: sliceName | Context: Name | None
**Dependencies:** Child1, Child2
**Used In:** Parent1, Parent2
```

### Database Tables
```markdown
### TableName
**Table:** table_name
**Purpose:** Brief description
**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|

**Indexes:** idx_name (columns) - Purpose
**Relationships:**
- Has many: Table (this.id → other.fk)
- Belongs to: Table (this.fk → other.id)
```

### Domain Entities
```markdown
### EntityName
**Path:** src/domain/entities/Entity.ts
**Aggregate Root:** Yes/No
**Identity:** IdentityType
**Properties:** prop: Type
**Methods:** methodName(params): ReturnType - Description
**Business Rules:** Rule list
**Domain Events:** EventName list
```

### Environment Variables
```markdown
#### VAR_NAME
**Type:** string | number | enum
**Required:** Yes/No
**Default:** value or None
**Example:** safe example
**Description:** What it controls
**Used in:** file:line
```

### Integrations
```markdown
### ServiceName (Category)
**Service:** Full name
**Purpose:** What for
**SDK:** npm-package (version)
**Implementation:** src/adapters/path/file.ts
**Environment Variables:** VAR_NAME (required/optional)
**API Methods Used:** method - purpose
**Rate Limits:** X per second
**Error Handling:** Strategy
```

### Deployment Environments
```markdown
### EnvironmentName
**URL:** https://url
**Purpose:** Description
**Database:** Details
**Branch:** git-branch
**Deploy Trigger:** Automatic/Manual
**Access:** SSH/DB/Logs details
```

### Tests (Unit/Integration/E2E)
```markdown
#### TestFile.test.ts
**Path:** tests/path/to/TestFile.test.ts
**Tests:** src/path/to/SourceFile.ts (or feature description)
**Coverage:**
- Scenario 1
- Scenario 2
**Test Count:** X tests
**Last Updated:** YYYY-MM-DD
```

---

## Extraction Patterns

### Routes
- **Handler location:** Find controller method, use `grep -n`
- **Auth level:** authenticate = Authenticated, authorizeAdmin = Admin, none = Public
- **Use case:** Search for `new.*UseCase` in controller
- **Purpose:** Infer from method name or route path

### Frontend
- **Component type:**
  - In src/pages/ → Page
  - Has API calls/complex state → Container
  - Pure UI → Presentation
- **Props:** Extract TypeScript interface
- **State:** Check for useState, useSelector, useContext
- **Dependencies:** Parse imports (exclude utils)
- **Parents:** `grep -r "import.*ComponentName"`

### Database
- **From migrations:** Parse CREATE TABLE, columns, constraints
- **Relationships:** FOREIGN KEY or REFERENCES
- **Indexes:** CREATE INDEX statements
- **Purpose:** Infer from table name

### Domain Models
- **Entity vs Value Object:**
  - Has identity (id field) → Entity
  - Immutable, no id → Value Object
- **Business rules:** Look for `Result.fail()`, `throw new Error()`
- **Domain events:** Search for `emitEvent(` or `DomainEvent`
- **Methods:** Extract public method signatures

### Environment
- **Required:** Check if code throws error when missing
- **Default:** Look for `|| 'default'` pattern
- **Type:** Infer from usage (connection string, number, etc.)

### Integrations
- **Service:** From import statement (e.g., `import Stripe from 'stripe'`)
- **SDK version:** Check package.json
- **Env vars:** Search for `process.env.*API_KEY` in adapter
- **Methods used:** Look for external API calls in adapter

### Deployment
- **Pipeline stages:** Parse workflow YAML jobs
- **Branch → environment:** Check `if: github.ref == 'refs/heads/branch'`
- **Infrastructure:** Parse Terraform/CloudFormation resource blocks
- **Deploy process:** Read deployment scripts

### Tests
- **Test type:**
  - tests/domain/, tests/application/ → Unit tests
  - tests/integration/ → Integration tests
  - tests/e2e/ → E2E tests
  - Imports single class → Unit, multiple components → Integration
- **Source file:** Infer from path (tests/domain/X → src/domain/X) or check imports
- **Test count:** `grep -c "^\s*it("`
- **Coverage:** Read describe/it blocks to understand what's tested

---

## Quality Checks

Before committing doc updates:

**All docs:**
- [ ] Changelog entry added with date
- [ ] Formatting consistent with existing entries
- [ ] No placeholder/TODO text left in

**Routes:**
- [ ] Handler has file:line
- [ ] Middleware order matches route definition
- [ ] Use case linked

**Frontend:**
- [ ] Component type accurate
- [ ] Props interface complete
- [ ] Dependencies and parents identified

**Database:**
- [ ] Foreign keys identified as relationships
- [ ] Indexes documented with purpose
- [ ] Migration history updated

**Domain Models:**
- [ ] Entity/VO classification correct
- [ ] Business rules extracted
- [ ] Domain events listed

**Environment:**
- [ ] Required vs optional clear
- [ ] Security notes for secrets
- [ ] Default values documented

**Integrations:**
- [ ] SDK version from package.json
- [ ] Error handling described
- [ ] Test mode instructions

**Deployment:**
- [ ] Pipeline stages match workflow
- [ ] Infrastructure changes reflected
- [ ] Rollback procedures accurate

**Tests:**
- [ ] Test type correctly identified
- [ ] Source file/feature clear
- [ ] Test count accurate
- [ ] Coverage areas listed

---

## Special Cases

**Route removed:** Move to "Deprecated Routes" with date + reason

**Component removed:** Remove entirely, update parents

**Table removed:** Move to "Deprecated" with migration info

**Entity/VO removed:** Remove entirely

**Env var removed:** Move to comment or remove if unused

**Integration removed:** Move to "Deprecated Integrations" with removal date

**Infrastructure changed:** Update affected services + connection strings

---

## Anti-Patterns

**DON'T:**
- Document every prop detail (keep concise)
- Copy entire code blocks
- Document test files
- Update docs for typo fixes
- Add obvious descriptions

**DO:**
- Focus on connections (what calls what)
- Document public APIs only
- Keep scannable
- Update on behavior changes
- Link to source code

---

## Inferring Descriptions

**Routes:**
- POST /api/resource → "Create new resource"
- GET /api/resource/:id → "Retrieve resource by ID"
- PATCH /api/resource/:id → "Update resource"
- DELETE /api/resource/:id → "Delete resource"

**Components:**
- *Card → Display information in card format
- *List → Display collection of items
- *Form → Input form for data
- *Modal → Modal dialog for interaction

**Database:**
- Table name plural (users, orders) → Store [singular] records
- Junction tables (user_roles) → Map relationships

**Domain:**
- Methods starting with "validate" → Validation logic
- Methods starting with "calculate" → Computation logic
- Methods starting with "can" → Check business rule