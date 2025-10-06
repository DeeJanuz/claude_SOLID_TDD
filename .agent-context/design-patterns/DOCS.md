# Documentation Maintenance Pattern

## Context
This pattern is for **documentation updater agents** that run AFTER commits. The agent analyzes git diffs, searches the codebase, and updates living documentation to reflect changes.

**Trigger:** After successful commit
**Input:** Git diff, codebase access
**Output:** Updated documentation files

---

## Documentation Files to Maintain

### 1. docs/routes.md
**Tracks:** API routes, endpoints, handlers, middleware
**Updates when:** Routes added/modified/removed in infrastructure/http layer

### 2. docs/frontend.md
**Tracks:** Components, pages, UI structure, props, dependencies
**Updates when:** Components/pages added/modified/removed

### 3. docs/database.md
**Tracks:** Database tables, columns, relationships, indexes, migrations
**Updates when:** Migrations added, schema changes

### 4. docs/domain-models.md
**Tracks:** Entities, value objects, aggregates, domain services, business rules
**Updates when:** Domain layer files added/modified

### 5. docs/environment.md
**Tracks:** Environment variables, configuration, secrets
**Updates when:** New env vars referenced in code

### 6. docs/integrations.md
**Tracks:** Third-party services, APIs, SDKs, webhooks
**Updates when:** External service integrations added/modified

### 7. docs/deployment.md
**Tracks:** Deployment procedures, CI/CD pipelines, infrastructure, environments
**Updates when:** CI/CD configs, Dockerfile, infrastructure code changes

### 8. docs/architecture-decisions.md
**Tracks:** Architectural decisions and rationale (ADRs)
**Updates when:** Manual only - not auto-updated

### 9. docs/test-index.md
**Tracks:** Test files, test coverage, what each test suite covers
**Updates when:** Test files added/modified/removed

---

## Agent Workflow

### Step 1: Analyze Git Diff
```bash
# Get files changed in last commit
git diff HEAD~1 --name-only

# Get detailed diff
git diff HEAD~1
```

### Step 2: Determine Documentation Updates Needed

**Decision Tree:**
```
What files changed?
│
├─ src/infrastructure/http/routes/* OR controllers/*
│  └─ Update docs/routes.md
│
├─ src/pages/* OR src/components/*
│  └─ Update docs/frontend.md
│
├─ migrations/* OR db/schema/* OR prisma/schema.prisma
│  └─ Update docs/database.md
│
├─ src/domain/entities/* OR value-objects/* OR aggregates/* OR services/*
│  └─ Update docs/domain-models.md
│
├─ src/infrastructure/config/* OR mentions process.env.*
│  └─ Update docs/environment.md
│
├─ src/adapters/* with external API/SDK imports
│  └─ Update docs/integrations.md
│
├─ .github/workflows/* OR Dockerfile OR docker-compose.yml OR infrastructure/*
│  └─ Update docs/deployment.md
│
├─ tests/* OR test/* OR **/*.test.* OR **/*.spec.*
│  └─ Update docs/test-index.md
│
└─ docs/architecture-decisions.md
   └─ Manual updates only (not auto-maintained)
```

### Step 3: Extract Information

**For Route Changes:**
1. Identify HTTP method and path from router configuration
2. Find handler function location (file:line)
3. Identify middleware chain
4. Extract request/response types from handler
5. Find related use case in application layer
6. Determine authentication requirements

**For Frontend Changes:**
1. Identify component name and type (Page/Container/Presentation)
2. Extract Props interface from TypeScript
3. Find child component dependencies (imports)
4. Identify state management (useState, Redux, Context)
5. Find parent components (search for imports of this component)
6. Determine route path (if it's a page component)

### Step 4: Update Documentation

**Rules:**
- Add new entries in appropriate sections
- Update existing entries if modified
- Move to "Deprecated" section if removed
- Maintain consistent formatting
- Add changelog entry with date
- Keep alphabetical or logical ordering

---

## Route Documentation Pattern

### What to Extract

**From route definition:**
```typescript
// src/infrastructure/http/routes/userRoutes.ts
router.post('/api/users/:id',
  authenticate,
  authorizeOwnerOrAdmin,
  UserController.update
)
```

**Extract:**
- Method: `POST`
- Path: `/api/users/:id`
- Handler: `UserController.update` → Find file location
- Middleware: `authenticate`, `authorizeOwnerOrAdmin`

**From controller:**
```typescript
// src/infrastructure/http/controllers/UserController.ts:45
async update(req: Request, res: Response) {
  const useCase = new UpdateUserUseCase(dependencies)
  const result = await useCase.execute(req.body)
  // ...
}
```

**Extract:**
- Handler location: `src/infrastructure/http/controllers/UserController.ts:45`
- Use case: `UpdateUserUseCase`

**From use case:**
```typescript
// src/application/use-cases/UpdateUserUseCase.ts
class UpdateUserUseCase {
  async execute(data: UpdateUserDTO): Promise<Result<User>>
}
```

**Extract:**
- Use case location: `src/application/use-cases/UpdateUserUseCase.ts`

### Documentation Entry Format

```markdown
#### [METHOD] [PATH]
**Handler:** src/path/to/controller.ts:lineNumber
**Purpose:** [Infer from method name or add generic description]
**Auth:** [Determined from middleware - authenticate, authorizeAdmin, etc.]
**Middleware:** [List from route definition]
**Use Case:** src/application/use-cases/UseCaseName.ts
**Request:** [Extract from DTO or controller params]
**Response:** [Extract from return type or common patterns]
```

### Search Commands for Routes

```bash
# Find all route definitions
grep -r "router\." src/infrastructure/http/routes/

# Find handler implementation
grep -r "ControllerName.methodName" src/

# Find use case
grep -r "new.*UseCase" src/infrastructure/http/controllers/

# Find middleware definitions
grep -r "export.*middleware" src/infrastructure/http/middleware/
```

### Example Route Update

**Diff shows:**
```diff
+ router.post('/api/orders', authenticate, OrderController.create)
```

**Agent actions:**
1. Search for `OrderController.create` → Find `src/infrastructure/http/controllers/OrderController.ts:23`
2. Read that file, extract use case → `CreateOrderUseCase`
3. Read `CreateOrderUseCase`, extract DTO types
4. Determine auth from middleware → `authenticate` = "Authenticated user"
5. Add to docs/routes.md under "Order Routes" section:

```markdown
#### POST /api/orders
**Handler:** src/infrastructure/http/controllers/OrderController.ts:23
**Purpose:** Create new order
**Auth:** Authenticated user
**Middleware:** authenticate
**Use Case:** src/application/use-cases/CreateOrderUseCase.ts
**Request:**
\`\`\`json
{
  "items": [{ "productId": "string", "quantity": number }]
}
\`\`\`
**Response:**
\`\`\`json
{
  "orderId": "uuid",
  "status": "pending"
}
\`\`\`
```

6. Add changelog entry:
```markdown
| 2025-09-30 | Added order creation endpoint | POST /api/orders | Agent |
```

---

## Frontend Documentation Pattern

### What to Extract

**From component file:**
```typescript
// src/components/user/ProfileCard.tsx
interface ProfileCardProps {
  user: User
  onEdit?: () => void
  isOwner: boolean
}

export const ProfileCard: React.FC<ProfileCardProps> = ({ user, onEdit, isOwner }) => {
  const [isEditing, setIsEditing] = useState(false)
  const { theme } = useContext(ThemeContext)

  return (
    <Card>
      <Avatar src={user.avatarUrl} />
      <UserInfo user={user} />
      {isOwner && <Button onClick={onEdit}>Edit</Button>}
    </Card>
  )
}
```

**Extract:**
- Component name: `ProfileCard`
- Path: `src/components/user/ProfileCard.tsx`
- Type: `Presentation` (no API calls) or `Container` (has logic/API)
- Props: Interface definition
- State: `useState` → Local state
- Context: `useContext(ThemeContext)` → Theme context
- Dependencies: `Card`, `Avatar`, `UserInfo`, `Button`

**Find parent components:**
```bash
# Search for imports of this component
grep -r "import.*ProfileCard" src/
```

### Documentation Entry Format

```markdown
### ComponentName
**Path:** src/path/to/Component.tsx
**Purpose:** [Brief description of what component displays/does]
**Type:** [Page | Container | Presentation]
**Props:**
\`\`\`typescript
interface Props {
  prop: type
}
\`\`\`
**State/Context:** [useState for X | Redux: sliceName | Context: ContextName | None]
**Dependencies:** [List child components used]
**Used In:** [List parent components that import this]
```

### Component Type Classification

**Page:**
- Located in `src/pages/`
- Used directly in router
- No props from parent (gets data from URL params/query)

**Container:**
- Has state management or API calls
- Orchestrates child components
- Contains business logic

**Presentation:**
- Pure UI, no side effects
- Only displays what props provide
- No state or minimal local UI state

### Search Commands for Frontend

```bash
# Find all pages
find src/pages -name "*.tsx" -o -name "*.jsx"

# Find component imports (to determine dependencies)
grep "^import.*from" src/components/path/Component.tsx

# Find parent components (who imports this component)
grep -r "import.*ComponentName" src/

# Find state management usage
grep -r "useSelector\|useState\|useContext" src/components/path/

# Find route definitions
grep -r "path=\|<Route" src/
```

### Example Frontend Update

**Diff shows:**
```diff
+ // src/components/dashboard/StatsCard.tsx
+ interface StatsCardProps {
+   title: string
+   value: number
+   trend: 'up' | 'down'
+ }
+ export const StatsCard: React.FC<StatsCardProps> = ...
```

**Agent actions:**
1. Read full file content
2. Identify type → No API calls, no state = Presentation
3. Extract props interface
4. Find child components → Search imports: `Icon`, `Card` (shared)
5. Find parents → `grep -r "import.*StatsCard" src/` → Found in `DashboardPage.tsx`
6. Add to docs/frontend.md under "Components/dashboard" section:

```markdown
#### StatsCard
**Path:** src/components/dashboard/StatsCard.tsx
**Purpose:** Display single metric with trend indicator
**Type:** Presentation
**Props:**
\`\`\`typescript
interface Props {
  title: string
  value: number
  trend: 'up' | 'down'
}
\`\`\`
**State/Context:** None
**Dependencies:**
- Card (Shared)
- Icon (Shared)
**Used In:** DashboardPage
```

7. Update `DashboardPage` entry to list `StatsCard` as dependency

8. Add changelog:
```markdown
| 2025-09-30 | Added stats card component | StatsCard | Agent |
```

---

## Database Documentation Pattern

### What to Extract

**From migration files:**
```sql
-- migrations/001_create_users_table.sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
```

**Extract:**
- Table name: `users`
- Columns: id, email, password_hash, created_at (with types and constraints)
- Indexes: `idx_users_email` on email column
- Migration file: `migrations/001_create_users_table.sql`

**From ORM models (Prisma example):**
```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  posts     Post[]   // Relationship
  createdAt DateTime @default(now())
}

model Post {
  id       String @id @default(uuid())
  userId   String
  user     User   @relation(fields: [userId], references: [id])
}
```

**Extract:**
- Tables: User, Post
- Relationships: User has many Posts (1:N)
- Foreign keys: Post.userId → User.id

### Documentation Entry Format

```markdown
### TableName
**Table:** table_name
**Purpose:** [Brief description]
**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PRIMARY KEY | [Description] |

**Indexes:**
- index_name (columns) - Purpose

**Relationships:**
- Has many: OtherTable (table.id → other.foreign_key)
- Belongs to: ParentTable (table.foreign_key → parent.id)
```

### Search Commands for Database

```bash
# Find all migrations
find migrations/ -name "*.sql" -o -name "*.js"
ls -la db/migrate/

# Find Prisma schema
find . -name "schema.prisma"

# Find table references in code
grep -r "users\|User" src/adapters/repositories/

# Find recent migrations
git log --oneline -- migrations/
```

### Example Database Update

**Diff shows:**
```diff
+ -- migrations/003_create_orders_table.sql
+ CREATE TABLE orders (
+   id UUID PRIMARY KEY,
+   user_id UUID NOT NULL REFERENCES users(id),
+   total INTEGER NOT NULL,
+   created_at TIMESTAMP DEFAULT NOW()
+ );
```

**Agent actions:**
1. Read migration file completely
2. Extract table structure
3. Identify foreign key: `user_id REFERENCES users(id)` → Relationship to users table
4. Add to docs/database.md:

```markdown
### Orders
**Table:** orders
**Purpose:** Store customer orders
**Columns:**
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | UUID | PRIMARY KEY | Order unique identifier |
| user_id | UUID | FOREIGN KEY, NOT NULL | Reference to users table |
| total | INTEGER | NOT NULL | Order total in cents |
| created_at | TIMESTAMP | DEFAULT NOW() | Order creation timestamp |

**Relationships:**
- Belongs to: User (orders.user_id → users.id)
```

5. Update Users table entry to add relationship:
```markdown
**Relationships:**
- Has many: Orders (users.id → orders.user_id)
```

6. Update migration history:
```markdown
| 003 | 2025-09-30 | Add orders table | migrations/003_create_orders_table.sql |
```

7. Update relationships diagram
8. Add changelog entry

---

## Domain Models Documentation Pattern

### What to Extract

**From Entity files:**
```typescript
// src/domain/entities/User.ts
export class User {
  private constructor(
    public readonly id: UserId,
    private email: Email,
    private status: UserStatus
  ) {}

  changeEmail(newEmail: Email): Result<void> {
    if (this.status === UserStatus.Deactivated) {
      return Result.fail('Cannot change email for deactivated user')
    }
    this.email = newEmail
    this.emitEvent(new EmailChanged(this.id, newEmail))
    return Result.ok()
  }

  deactivate(): void {
    this.status = UserStatus.Deactivated
    this.emitEvent(new UserDeactivated(this.id))
  }
}
```

**Extract:**
- Entity name: User
- Identity: UserId
- Properties: email (Email), status (UserStatus)
- Methods: changeEmail(), deactivate()
- Business rules: Cannot change email when deactivated
- Domain events: EmailChanged, UserDeactivated

**From Value Objects:**
```typescript
// src/domain/value-objects/Email.ts
export class Email {
  private constructor(private readonly value: string) {}

  static create(value: string): Result<Email> {
    if (!Email.isValid(value)) {
      return Result.fail('Invalid email format')
    }
    return Result.ok(new Email(value))
  }

  private static isValid(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)
  }
}
```

**Extract:**
- Value object: Email
- Validation: Email regex pattern
- Immutable: No setters, private constructor
- Factory: create() method

### Documentation Entry Format

**For Entities:**
```markdown
### EntityName
**Path:** src/domain/entities/EntityName.ts
**Aggregate Root:** Yes/No
**Identity:** IdentityType
**Properties:**
- prop: Type (value object/primitive)

**Methods:**
- methodName(params): ReturnType - Description

**Business Rules:**
- Rule 1
- Rule 2

**Domain Events:**
- EventName
```

**For Value Objects:**
```markdown
### ValueObjectName
**Path:** src/domain/value-objects/ValueObjectName.ts
**Properties:** prop (type)
**Validation:**
- Rule 1
- Rule 2

**Methods:**
- static create(value): Result<ValueObject> - Factory with validation
```

### Search Commands for Domain Models

```bash
# Find all entities
find src/domain/entities -name "*.ts"

# Find all value objects
find src/domain/value-objects -name "*.ts"

# Find aggregates
find src/domain/aggregates -name "*.ts"

# Find domain services
find src/domain/services -name "*.ts"

# Find domain events
grep -r "emitEvent\|DomainEvent" src/domain/

# Find business rules
grep -r "Result.fail\|throw.*Error" src/domain/entities/
```

### Example Domain Model Update

**Diff shows:**
```diff
+ // src/domain/entities/Order.ts
+ export class Order {
+   private constructor(
+     public readonly id: OrderId,
+     private items: OrderItem[],
+     private status: OrderStatus
+   ) {}
+
+   addItem(item: OrderItem): Result<void> {
+     if (this.status !== OrderStatus.Draft) {
+       return Result.fail('Cannot add items to non-draft order')
+     }
+     this.items.push(item)
+     return Result.ok()
+   }
+ }
```

**Agent actions:**
1. Read entire entity file
2. Identify it's an entity (has identity, mutable state)
3. Extract properties, methods, business rules
4. Search for domain events: `grep "emitEvent" src/domain/entities/Order.ts`
5. Add to docs/domain-models.md under "Entities":

```markdown
### Order
**Path:** src/domain/entities/Order.ts
**Aggregate Root:** Yes
**Identity:** OrderId (UUID)
**Properties:**
- items: OrderItem[] (entity collection)
- status: OrderStatus (value object)

**Methods:**
- `addItem(item: OrderItem): Result<void>` - Add item to order

**Business Rules:**
- Can only add items to draft orders
- Must have at least one item to submit

**Domain Events:**
- OrderCreated
- ItemAdded
- OrderSubmitted
```

6. Add changelog entry

---

## Environment Variables Documentation Pattern

### What to Extract

**From code references:**
```typescript
// src/infrastructure/config/database.ts
const dbUrl = process.env.DATABASE_URL
if (!dbUrl) {
  throw new Error('DATABASE_URL is required')
}

// src/infrastructure/auth/JwtService.ts
const secret = process.env.JWT_SECRET || 'default-secret'
const expiresIn = process.env.JWT_EXPIRES_IN || '7d'
```

**Extract:**
- Variable name: DATABASE_URL, JWT_SECRET, JWT_EXPIRES_IN
- Required: DATABASE_URL (throws if missing), JWT_SECRET (has default)
- Default values: JWT_EXPIRES_IN = '7d'
- Used in: database.ts, JwtService.ts

**From .env.example:**
```bash
# Database
DATABASE_URL=postgresql://localhost:5432/mydb

# Auth
JWT_SECRET=change-me
JWT_EXPIRES_IN=7d

# Email
SENDGRID_API_KEY=
```

**Extract:**
- Categories: Database, Auth, Email
- Example values (safe for documentation)

### Documentation Entry Format

```markdown
#### VARIABLE_NAME
**Type:** type (connection string, enum, number, etc.)
**Required:** Yes/No
**Default:** value or None
**Example:** safe example value
**Description:** What this variable controls
**Used in:** file-path:line
**Security:** Any security notes (never commit, rotate quarterly, etc.)
```

### Search Commands for Environment Variables

```bash
# Find all process.env references
grep -rn "process\.env\." src/

# Find required variables (with validation)
grep -rn "process\.env\..*||" src/
grep -rn "throw.*required" src/infrastructure/config/

# Find .env files
find . -name ".env*" | grep -v node_modules

# Find config validation
find src/infrastructure/config -name "*.ts"
```

### Example Environment Variable Update

**Diff shows:**
```diff
+ // src/adapters/email/SendGridService.ts
+ const apiKey = process.env.SENDGRID_API_KEY
+ if (!apiKey) {
+   throw new Error('SENDGRID_API_KEY is required')
+ }
```

**Agent actions:**
1. Detect new `process.env.SENDGRID_API_KEY` reference
2. Determine if required (throws error = yes)
3. Find file location with line number
4. Check if there's a default value (no)
5. Infer type from usage (string, API key)
6. Add to docs/environment.md under "External Services":

```markdown
#### SENDGRID_API_KEY
**Type:** string (API key)
**Required:** Yes
**Default:** None
**Example:** SG.abc123def456...
**Description:** SendGrid API key for sending emails
**Used in:** src/adapters/email/SendGridService.ts:5
**Security:** NEVER commit. Get from SendGrid dashboard. Rotate quarterly.
```

7. Update .env.example template if it exists
8. Add changelog entry

---

## Integrations Documentation Pattern

### What to Extract

**From adapter files:**
```typescript
// src/adapters/payment/StripePaymentGateway.ts
import Stripe from 'stripe'

export class StripePaymentGateway implements IPaymentGateway {
  private stripe: Stripe

  constructor() {
    this.stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
      apiVersion: '2023-10-16'
    })
  }

  async charge(amount: Money): Promise<PaymentResult> {
    try {
      const charge = await this.stripe.charges.create({
        amount: amount.cents,
        currency: 'usd'
      })
      return PaymentResult.success(charge.id)
    } catch (error) {
      return PaymentResult.failure(error.message)
    }
  }
}
```

**Extract:**
- Service: Stripe
- SDK: 'stripe' npm package
- Purpose: Payment processing
- Implementation file: src/adapters/payment/StripePaymentGateway.ts
- API version: 2023-10-16
- Env vars: STRIPE_SECRET_KEY
- API methods used: charges.create
- Error handling: try/catch with failure result

**From package.json:**
```json
{
  "dependencies": {
    "stripe": "^14.0.0",
    "@sendgrid/mail": "^8.0.0"
  }
}
```

**Extract:**
- External SDKs and versions

### Documentation Entry Format

```markdown
### ServiceName (Category)
**Service:** Full service name
**Purpose:** What it's used for
**SDK:** npm package name
**Implementation:** file-path
**Documentation:** URL to official docs

**Environment Variables:**
- VAR_NAME - Description (required/optional)

**API Endpoints/Methods Used:**
- method/endpoint - Purpose

**Rate Limits:**
- X requests per second

**Webhooks:**
- event.name → handler-file:line

**Error Handling:**
- Retry strategy
- Circuit breaker
- Fallback behavior

**Test Mode:**
- How to use in development
```

### Search Commands for Integrations

```bash
# Find external SDK imports
grep -r "^import.*from ['\"]" src/adapters/ | grep -v "^@/"

# Find package.json dependencies
cat package.json | grep -A 50 "dependencies"

# Find API key usage
grep -rn "process\.env\..*API_KEY\|process\.env\..*SECRET" src/

# Find webhook handlers
grep -rn "webhook" src/infrastructure/http/

# Find external API calls
grep -rn "axios\|fetch\|\.create\|\.post\|\.get" src/adapters/
```

### Example Integration Update

**Diff shows:**
```diff
+ // src/adapters/email/SendGridEmailService.ts
+ import sgMail from '@sendgrid/mail'
+
+ export class SendGridEmailService implements IEmailService {
+   constructor() {
+     sgMail.setApiKey(process.env.SENDGRID_API_KEY!)
+   }
+
+   async send(to: string, subject: string, body: string): Promise<Result> {
+     const msg = { to, from: 'noreply@app.com', subject, html: body }
+     await sgMail.send(msg)
+   }
+ }
```

**Agent actions:**
1. Detect new external SDK import: `@sendgrid/mail`
2. Read adapter file to understand usage
3. Extract env vars: SENDGRID_API_KEY
4. Find API methods used: `sgMail.send()`
5. Check package.json for version
6. Add to docs/integrations.md:

```markdown
### SendGrid (Email Service)
**Service:** SendGrid Email API
**Purpose:** Send transactional emails
**SDK:** @sendgrid/mail npm package (v8.0.0)
**Implementation:** src/adapters/email/SendGridEmailService.ts
**Documentation:** https://docs.sendgrid.com/

**Environment Variables:**
- SENDGRID_API_KEY - API key (required)

**API Methods Used:**
- sgMail.send() - Send email

**Rate Limits:**
- 600 emails per second (varies by plan)

**Error Handling:**
- Retries: 3 attempts with exponential backoff
- Fallback: Log error and queue for manual processing

**Test Mode:**
- Use sandbox mode in development
- Mock: tests/helpers/fakes/FakeEmailService.ts
```

7. Update environment.md to link to this integration
8. Add changelog entry

---

## Deployment Documentation Pattern

### What to Extract

**From CI/CD workflow files:**
```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline
on:
  push:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test

  deploy-staging:
    needs: test
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - run: npm run deploy:staging

  deploy-production:
    needs: test
    if: github.ref == 'refs/heads/main'
    environment: production
    runs-on: ubuntu-latest
    steps:
      - run: npm run deploy:production
```

**Extract:**
- Workflow name: "CI/CD Pipeline"
- Triggers: Push to main, develop
- Jobs: test, deploy-staging, deploy-production
- Staging: Auto-deploy on develop branch
- Production: Auto-deploy on main branch with approval (environment: production)
- Pipeline stages: test → deploy

**From Dockerfile:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

**Extract:**
- Base image: node:18-alpine
- Port: 3000
- Build command: npm run build
- Start command: npm start
- Production dependencies only

**From infrastructure-as-code (Terraform/CloudFormation):**
```hcl
# infrastructure/main.tf
resource "aws_ecs_cluster" "main" {
  name = "production-cluster"
}

resource "aws_ecs_service" "app" {
  name            = "app-service"
  cluster         = aws_ecs_cluster.main.id
  desired_count   = 3

  load_balancer {
    target_group_arn = aws_lb_target_group.app.arn
  }
}

resource "aws_rds_instance" "main" {
  identifier        = "production-db"
  instance_class    = "db.t3.medium"
  engine            = "postgres"
  multi_az          = true
}
```

**Extract:**
- Cloud provider: AWS
- Services: ECS (cluster + service), RDS
- ECS cluster: production-cluster
- Desired count: 3 instances
- Database: PostgreSQL, db.t3.medium, multi-AZ enabled
- Load balancer: ALB configured

**From deployment scripts:**
```bash
# scripts/deploy.sh
#!/bin/bash
ENVIRONMENT=$1

echo "Deploying to $ENVIRONMENT..."
npm run build
docker build -t app:latest .
docker tag app:latest $ECR_REGISTRY/app:$ENVIRONMENT
docker push $ECR_REGISTRY/app:$ENVIRONMENT

# Run migrations
npm run migrate:up

# Deploy to ECS
aws ecs update-service \
  --cluster $ENVIRONMENT-cluster \
  --service app-service \
  --force-new-deployment
```

**Extract:**
- Deployment process: build → docker build → push → migrate → deploy
- Container registry: ECR
- Migrations: Run automatically during deployment
- Deployment method: ECS force-new-deployment

### Documentation Entry Format

**For Environments:**
```markdown
### EnvironmentName
**URL:** https://environment.example.com
**Purpose:** Description
**Database:** Database details
**Environment File:** .env.environmentname
**Branch:** Git branch that deploys here
**Deploy Trigger:** Automatic/Manual

**Access:**
- SSH: connection details
- Database: access method
- Logs: logging service
```

**For CI/CD Pipeline:**
```markdown
### Pipeline Name
**Workflow File:** path/to/workflow.yml

**Pipeline Stages:**
1. Stage 1 - Description
2. Stage 2 - Description

**Trigger Events:**
- Event 1 → Action
- Event 2 → Action

**Configuration:**
\`\`\`yaml
# Key workflow configuration
\`\`\`
```

**For Infrastructure:**
```markdown
#### ServiceType
**Service:** Service name (e.g., AWS ECS)
**Configuration:**
- Key setting: Value
- Instance type: Value
- Scaling: Min-Max

**Connection/Access:**
- Connection string or access details
```

### Search Commands for Deployment

```bash
# Find CI/CD workflows
find .github/workflows -name "*.yml" -o -name "*.yaml"

# Find Docker files
find . -name "Dockerfile" -o -name "docker-compose*.yml"

# Find infrastructure code
find infrastructure/ -name "*.tf" -o -name "*.yaml" -o -name "*.yml"
find . -name "*.tfvars"

# Find deployment scripts
find scripts/ -name "*deploy*" -o -name "*rollback*"

# Find Kubernetes manifests
find k8s/ -o -find deploy/ -name "*.yaml"

# Check for monitoring config
find . -name "*datadog*" -o -name "*newrelic*" -o -name "prometheus.yml"

# Find container registry usage
grep -rn "docker push\|docker pull\|ECR\|DockerHub" scripts/

# Find database migration commands
grep -rn "migrate\|migration" package.json scripts/
```

### Example Deployment Update

**Diff shows:**
```diff
+ # .github/workflows/ci-cd.yml
+ name: CI/CD Pipeline
+ on:
+   push:
+     branches: [main, develop]
+ jobs:
+   test:
+     runs-on: ubuntu-latest
+     steps:
+       - run: npm test
+   deploy-staging:
+     if: github.ref == 'refs/heads/develop'
+     steps:
+       - run: ./scripts/deploy.sh staging
```

**Agent actions:**
1. Read entire workflow file
2. Identify workflow name, triggers, jobs
3. Map branches to environments (develop → staging)
4. Identify deployment automation (auto on push)
5. Extract deployment script: `./scripts/deploy.sh`
6. Read deployment script to understand process
7. Update docs/deployment.md:

**Under "CI/CD Pipeline" section:**
```markdown
### GitHub Actions Workflow

**Workflow File:** `.github/workflows/ci-cd.yml`

**Pipeline Stages:**
1. **Test** - Run test suite
2. **Deploy to Staging** - Automatic on develop branch
3. **Deploy to Production** - Manual approval required on main branch

**Trigger Events:**
- Push to `develop` → Deploy to staging
- Push to `main` → Deploy to production (requires approval)
- Pull request → Run tests only

**Configuration:**
\`\`\`yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline
on:
  push:
    branches: [main, develop]
\`\`\`
```

**Under "Deploying to Staging" section:**
```markdown
### Deploying to Staging

**Automatic deployment on push to `develop` branch:**

\`\`\`bash
# Push to trigger deployment
git push origin develop

# Monitor deployment in GitHub Actions
\`\`\`

**Deployment steps (automated):**
1. Run tests
2. Build application
3. Build Docker image
4. Push to container registry
5. Run database migrations
6. Deploy to ECS
7. Run health checks
```

8. Add changelog entry

### Special Deployment Updates

**Dockerfile changed:**
1. Update "Docker Configuration" section
2. Update base image if changed
3. Update exposed ports
4. Update build/start commands
5. Note any optimization changes

**Infrastructure code changed:**
1. Identify affected services (ECS, RDS, etc.)
2. Update "Infrastructure" section for each service
3. Note scaling configuration changes
4. Update connection strings if endpoints changed
5. Update resource limits (CPU, memory)

**New environment added:**
1. Add new environment section
2. Document URL, purpose, database
3. Add to deployment procedures
4. Update CI/CD pipeline section
5. Document access methods

**Monitoring/logging configuration changed:**
1. Update "Monitoring & Logging" section
2. Update dashboard URLs
3. Update alert thresholds
4. Update log group names
5. Document new metrics if added

---

## Test Documentation Pattern

### What to Extract

**From test files:**
```typescript
// tests/domain/entities/User.test.ts
describe('User Entity', () => {
  describe('Email Validation', () => {
    it('should reject invalid email format', () => {
      const result = Email.create('invalid-email')
      expect(result.isFailure).toBe(true)
    })

    it('should accept valid email format', () => {
      const result = Email.create('user@example.com')
      expect(result.isSuccess).toBe(true)
    })
  })

  describe('User Deactivation', () => {
    it('should emit UserDeactivated event', () => {
      const user = User.create(validProps)
      user.deactivate()
      expect(user.domainEvents).toContainEqual(UserDeactivated)
    })
  })
})
```

**Extract:**
- Test file path: `tests/domain/entities/User.test.ts`
- Source file tested: `src/domain/entities/User.ts` (infer from path or imports)
- Test type: Unit test (in tests/domain/)
- Test suites: Email Validation, User Deactivation
- Test count: 3 tests shown
- Coverage areas: Email validation, business logic, domain events

**From integration test:**
```typescript
// tests/integration/api/auth.integration.test.ts
import { AuthController } from '@/infrastructure/http/controllers/AuthController'
import { testServer } from '@/tests/helpers/testServer'

describe('Authentication API', () => {
  it('POST /api/auth/login - successful login', async () => {
    const response = await testServer
      .post('/api/auth/login')
      .send({ email: 'user@test.com', password: 'password' })

    expect(response.status).toBe(200)
    expect(response.body.token).toBeDefined()
  })
})
```

**Extract:**
- Test type: Integration test (tests API layer)
- Endpoints tested: POST /api/auth/login
- Dependencies: AuthController, testServer
- Purpose: Verify authentication flow end-to-end

**From E2E test:**
```typescript
// tests/e2e/user-registration.e2e.test.ts
describe('User Registration Flow', () => {
  it('should complete full registration flow', async () => {
    await page.goto('/register')
    await page.fill('[name="email"]', 'newuser@test.com')
    await page.click('button[type="submit"]')
    await expect(page).toHaveURL('/verify-email')
  })
})
```

**Extract:**
- Test type: E2E (browser-based user flow)
- User flow: Registration → Email verification
- Pages tested: RegisterPage, EmailVerificationPage
- Scenario count: 1 complete flow

### Documentation Entry Format

**For Unit Tests:**
```markdown
#### TestFileName.test.ts
**Path:** tests/path/to/TestFile.test.ts
**Tests:** src/path/to/SourceFile.ts
**Coverage:**
- Feature/function 1
- Feature/function 2
- Edge case handling
**Test Count:** X tests
**Last Updated:** YYYY-MM-DD
```

**For Integration Tests:**
```markdown
#### integration-test.integration.test.ts
**Path:** tests/integration/path/test.integration.test.ts
**Tests:** Feature description (e.g., Authentication flow)
**Dependencies:**
- Component1
- Component2
**Coverage:**
- Scenario 1
- Scenario 2
**Test Count:** X tests
**Last Updated:** YYYY-MM-DD
```

**For E2E Tests:**
```markdown
#### feature.e2e.test.ts
**Path:** tests/e2e/feature.e2e.test.ts
**User Flow:** Description of user journey
**Pages/Components Tested:**
- PageName1
- PageName2
**API Endpoints:** List endpoints involved
**Test Count:** X scenarios
**Last Updated:** YYYY-MM-DD
```

### Search Commands for Tests

```bash
# Find all test files
find tests/ -name "*.test.*" -o -name "*.spec.*"
find . -name "*.test.ts" -o -name "*.spec.ts" | grep -v node_modules

# Find unit tests by layer
find tests/domain -name "*.test.ts"
find tests/application -name "*.test.ts"
find tests/infrastructure -name "*.test.ts"

# Find integration tests
find tests/integration -name "*.test.ts"

# Find E2E tests
find tests/e2e -name "*.test.ts"

# Find test utilities/helpers
find tests/helpers -o -find tests/mocks -o -find tests/factories

# Find what a test file tests (check imports)
grep "^import.*from.*src/" tests/path/to/test.test.ts

# Get test count in a file
grep -c "^\s*it(\|^\s*test(" tests/path/to/test.test.ts

# Find test coverage reports
find coverage/ -name "index.html" -o -name "coverage-summary.json"

# Find tests for specific source file
grep -r "from.*SourceFileName" tests/
```

### Determining Test Type

**By directory structure:**
- `tests/domain/` → Unit tests (Domain layer)
- `tests/application/` → Unit tests (Application layer)
- `tests/infrastructure/` → Unit tests (Infrastructure layer)
- `tests/integration/` → Integration tests
- `tests/e2e/` → E2E tests
- `tests/performance/` → Performance tests
- `tests/security/` → Security tests

**By test file imports:**
- Imports single class/function → Unit test
- Imports multiple components + test server → Integration test
- Imports `page` or browser automation → E2E test

**By test framework usage:**
- Jest/Vitest with mocks → Unit/Integration
- Supertest with API calls → API integration
- Playwright/Cypress → E2E

### Example Test Update

**Diff shows:**
```diff
+ // tests/domain/entities/Order.test.ts
+ describe('Order Entity', () => {
+   it('should add item to draft order', () => {
+     const order = Order.create({ status: OrderStatus.Draft })
+     const result = order.addItem(item)
+     expect(result.isSuccess).toBe(true)
+   })
+
+   it('should reject adding item to submitted order', () => {
+     const order = Order.create({ status: OrderStatus.Submitted })
+     const result = order.addItem(item)
+     expect(result.isFailure).toBe(true)
+   })
+ })
```

**Agent actions:**
1. Detect new test file: `tests/domain/entities/Order.test.ts`
2. Determine test type: Unit test (in domain layer)
3. Find source file: `src/domain/entities/Order.ts` (by path convention)
4. Read test file to extract coverage areas
5. Count tests: `grep -c "^\s*it("` → 2 tests
6. Add to docs/test-index.md under "Domain Layer Tests":

```markdown
#### Order.test.ts
**Path:** tests/domain/entities/Order.test.ts
**Tests:** src/domain/entities/Order.ts
**Coverage:**
- Adding items to draft orders
- Rejecting items when order is submitted (business rule)
- Order state management
**Test Count:** 2 tests
**Last Updated:** 2025-09-30
```

7. Update test coverage summary if coverage data available
8. Add changelog entry:
```markdown
| 2025-09-30 | Added Order entity tests | Order.test.ts | Agent |
```

### Test Removed

**When test file deleted:**
1. Find entry in docs/test-index.md
2. Move to "Deprecated/Removed Tests" section
3. Add metadata:
```markdown
#### OldFeature.test.ts (REMOVED)
**Removed:** 2025-09-30
**Reason:** Feature removed, test no longer applicable
**Source File:** src/domain/OldFeature.ts (also removed)
```

### Test Modified

**When test file modified:**
1. Find entry in docs/test-index.md
2. Update test count if changed
3. Update coverage areas if new scenarios added
4. Update "Last Updated" date
5. Add changelog entry

### Test Utilities Added

**When test helper/mock added:**
```diff
+ // tests/helpers/fakes/FakeOrderRepository.ts
+ export class FakeOrderRepository implements IOrderRepository {
+   private orders: Map<string, Order> = new Map()
+   async save(order: Order): Promise<void> {
+     this.orders.set(order.id, order)
+   }
+ }
```

**Agent actions:**
1. Detect new test utility
2. Determine purpose: In-memory fake repository for testing
3. Add to "Test Utilities & Helpers" table:

```markdown
| `FakeOrderRepository` | tests/helpers/fakes/FakeOrderRepository.ts | In-memory order repository for testing |
```

---

## Architecture Decisions (Manual Only)

**Important:** `docs/architecture-decisions.md` is NOT auto-maintained by agents.

This document is manually updated by developers when making significant architectural decisions. The doc-updater agent should:
- **NEVER** modify this file
- **NEVER** add ADRs automatically
- Only check if ADRs are referenced in commit messages

**Why manual?**
- ADRs require human judgment and context
- Document rationale, alternatives, and consequences
- Need team discussion before recording
- Not tied to specific code changes

---

## Special Cases

### Route Removed
1. Find entry in docs/routes.md
2. Move entire entry to "Deprecated Routes" section
3. Add metadata:
```markdown
### POST /api/old-endpoint (DEPRECATED)
**Deprecated:** [today's date]
**Reason:** [From commit message or infer]
**Migration:** [If replacement exists, link to new route]
**Remove After:** [Today's date + 90 days]
```

### Component Removed
1. Find entry in docs/frontend.md
2. Remove entirely (no deprecated section for components)
3. Update parent components to remove from dependencies list

### Props Changed
1. Find component entry
2. Update Props interface
3. Update changelog

### Route Handler Moved
1. Find route entry
2. Update **Handler:** line with new file:line
3. Update changelog

---

## Quality Checks

Before finalizing documentation update:

**For routes.md:**
- [ ] All new routes have handler locations with line numbers
- [ ] Middleware list matches route definition order
- [ ] Auth requirements are clear
- [ ] Request/response examples are present
- [ ] Use case is linked
- [ ] Changelog entry added

**For frontend.md:**
- [ ] Component type is accurate (Page/Container/Presentation)
- [ ] Props interface is complete and correctly formatted
- [ ] Dependencies list all imported components
- [ ] Parent components ("Used In") are identified
- [ ] State management is documented
- [ ] Changelog entry added

**For database.md:**
- [ ] All columns documented with types and constraints
- [ ] Foreign key relationships identified
- [ ] Indexes listed with purpose
- [ ] Migration history updated
- [ ] Relationships diagram updated (if applicable)
- [ ] Changelog entry added

**For domain-models.md:**
- [ ] Entity/Value Object classification is correct
- [ ] Business rules extracted from code
- [ ] Domain events identified
- [ ] Methods documented with signatures
- [ ] Aggregate boundaries identified
- [ ] Changelog entry added

**For environment.md:**
- [ ] Required vs optional clearly marked
- [ ] Default values documented
- [ ] Security notes added for sensitive variables
- [ ] Usage location (file:line) included
- [ ] Type and example value provided
- [ ] Changelog entry added

**For integrations.md:**
- [ ] SDK and version documented
- [ ] Environment variables listed
- [ ] API methods/endpoints used are documented
- [ ] Error handling strategy described
- [ ] Test mode instructions included
- [ ] Rate limits noted (if known)
- [ ] Changelog entry added

**For deployment.md:**
- [ ] CI/CD pipeline stages documented
- [ ] Environment configurations updated
- [ ] Infrastructure changes reflected
- [ ] Deployment procedures accurate
- [ ] Rollback procedures documented
- [ ] Monitoring/logging updates included
- [ ] Changelog entry added

**For test-index.md:**
- [ ] Test type correctly identified (unit/integration/e2e)
- [ ] Source file/feature being tested is clear
- [ ] Test count is accurate
- [ ] Coverage areas listed
- [ ] Test utilities table updated if helpers added
- [ ] Changelog entry added

**For architecture-decisions.md:**
- [ ] Do NOT auto-update this file
- [ ] Only humans should add ADRs

---

## Common Patterns

### Finding Line Numbers

```bash
# Get line number of function definition
grep -n "functionName" src/path/to/file.ts

# Example output: 45:  async update(req, res) {
# Use line 45 in documentation
```

### Inferring Purpose from Code

**Good indicators:**
- Function/method names: `createOrder` → "Create new order"
- Route paths: `/api/users/:id/activate` → "Activate user account"
- Use case names: `DeactivateUserUseCase` → "Deactivate user account"

**Generic fallbacks:**
- POST /api/resource → "Create new resource"
- GET /api/resource/:id → "Retrieve resource by ID"
- PATCH /api/resource/:id → "Update resource"
- DELETE /api/resource/:id → "Delete resource"

### Determining Auth Requirements

**Middleware → Auth Level:**
- `authenticate` → "Authenticated user"
- `authorizeAdmin` → "Admin only"
- `authorizeOwnerOrAdmin` → "Resource owner or admin"
- No auth middleware → "Public"

### Component Dependency Extraction

```typescript
// From this import block:
import { Button } from '@/components/shared/Button'
import { UserCard } from './UserCard'
import { formatDate } from '@/utils/date'

// Extract components only (not utils):
Dependencies:
- Button (Shared)
- UserCard (Components/user)
```

---

## Example Full Workflow

**Commit message:** "Add user profile editing feature"

**Diff summary:**
```
Modified: src/infrastructure/http/routes/userRoutes.ts
Added: src/infrastructure/http/controllers/UserController.ts
Added: src/application/use-cases/UpdateUserProfileUseCase.ts
Added: src/pages/user/EditProfilePage.tsx
Added: src/components/user/ProfileEditForm.tsx
Modified: src/components/user/ProfileHeader.tsx
```

**Agent Process:**

1. **Detect changes:** Route + Frontend changes
2. **Update docs/routes.md:**
   - Extract route: `PATCH /api/users/:id`
   - Find handler: `UserController.update` at line 45
   - Find middleware: `authenticate`, `authorizeOwnerOrAdmin`
   - Link use case: `UpdateUserProfileUseCase`
   - Add entry under "User Routes"
   - Add changelog

3. **Update docs/frontend.md:**
   - Add `EditProfilePage` under "Pages" section
     - Type: Page
     - Route: `/users/:id/edit`
     - Dependencies: `ProfileEditForm`, `DashboardLayout`
   - Add `ProfileEditForm` under "Components/user"
     - Type: Container (has form state)
     - Props: Extract interface
     - Dependencies: `Input`, `Button`, `Avatar`
     - Used in: `EditProfilePage`
   - Update `ProfileHeader` entry
     - Add new prop to interface
     - Update changelog
   - Add changelog entries

4. **Commit documentation updates:**
   ```
   docs: update routes and frontend docs for profile editing feature
   ```

---

## Automation Tips

**Use AST parsing when available:**
- Extract TypeScript interfaces programmatically
- Find imports automatically
- Detect component types by analyzing hooks/API calls

**Cache component relationships:**
- Build dependency graph on first scan
- Update incrementally with each commit

**Use git blame for authorship:**
```bash
git log -1 --format='%an' -- path/to/file
```

---

## Anti-Patterns

**DON'T:**
- ❌ Add every single prop detail (keep interfaces concise)
- ❌ Document internal/private components
- ❌ Copy entire code blocks (link to source instead)
- ❌ Document test files
- ❌ Update docs for typo fixes or formatting changes
- ❌ Add obvious descriptions ("Button component renders a button")

**DO:**
- ✅ Focus on architectural connections (what calls what)
- ✅ Document public APIs and contracts
- ✅ Keep entries scannable and concise
- ✅ Update when behavior/interface changes
- ✅ Maintain consistent formatting
- ✅ Add meaningful descriptions that explain purpose

---

## Quick Reference Commands

```bash
# Analyze last commit
git diff HEAD~1 --name-only
git diff HEAD~1

# === ROUTES ===
# Find route definitions
grep -r "router\.\(get\|post\|put\|patch\|delete\)" src/infrastructure/
# Find authentication middleware
grep -r "authenticate\|authorize" src/infrastructure/http/

# === FRONTEND ===
# Find component dependencies
grep "^import.*from" src/components/path/Component.tsx
# Find component usage
grep -r "import.*ComponentName" src/
# Find all pages
find src/pages -name "*.tsx" -o -name "*.jsx"

# === DATABASE ===
# Find migrations
find migrations/ -name "*.sql" -o -name "*.js"
# Find Prisma schema
find . -name "schema.prisma"
# Find table references
grep -r "tableName" src/adapters/repositories/

# === DOMAIN MODELS ===
# Find entities
find src/domain/entities -name "*.ts"
# Find value objects
find src/domain/value-objects -name "*.ts"
# Find domain events
grep -r "emitEvent\|DomainEvent" src/domain/
# Find business rules
grep -r "Result.fail\|throw.*Error" src/domain/entities/

# === ENVIRONMENT ===
# Find all env var references
grep -rn "process\.env\." src/
# Find required variables
grep -rn "throw.*required" src/infrastructure/config/
# Find .env files
find . -name ".env*" | grep -v node_modules

# === INTEGRATIONS ===
# Find external SDK imports
grep -r "^import.*from ['\"]" src/adapters/ | grep -v "^@/"
# Find API keys
grep -rn "process\.env\..*API_KEY\|process\.env\..*SECRET" src/
# Find webhook handlers
grep -rn "webhook" src/infrastructure/http/

# === DEPLOYMENT ===
# Find CI/CD workflows
find .github/workflows -name "*.yml" -o -name "*.yaml"
# Find Docker files
find . -name "Dockerfile" -o -name "docker-compose*.yml"
# Find infrastructure code
find infrastructure/ -name "*.tf" -o -name "*.yaml"
# Find deployment scripts
find scripts/ -name "*deploy*" -o -name "*rollback*"

# === TESTS ===
# Find all test files
find tests/ -name "*.test.*" -o -name "*.spec.*"
find . -name "*.test.ts" -o -name "*.spec.ts" | grep -v node_modules
# Find unit tests by layer
find tests/domain -name "*.test.ts"
find tests/application -name "*.test.ts"
# Find integration tests
find tests/integration -name "*.test.ts"
# Find E2E tests
find tests/e2e -name "*.test.ts"
# Get test count in a file
grep -c "^\s*it(\|^\s*test(" tests/path/to/test.test.ts
# Find what a test tests
grep "^import.*from.*src/" tests/path/to/test.test.ts

# === UTILITY ===
# Find line numbers
grep -n "functionName" src/path/file.ts
# Find recent changes to docs
git log --oneline -- docs/
```