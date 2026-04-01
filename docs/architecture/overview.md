# WBS-TOOL Architecture Overview

**Project:** WBS-TOOL — Work Breakdown Structure Management Tool  
**Date:** 2026-04-01  
**Stack:** C#/.NET 10.0 (Backend) + React 18.2.0/TypeScript (Frontend)  
**Database:** MariaDB 11.7.2 (Docker)

---

## 1. System Architecture

### Monorepo Structure

```
WBS-TOOL (Monorepo)
├── WBS_BE/                      # ASP.NET Core backend (Clean Architecture)
│   ├── src/
│   │   ├── WBS.API/             # API layer (controllers, middleware, entry point)
│   │   │   └── Program.cs       # Bootstrap: DI, Serilog, middleware pipeline
│   │   ├── WBS.Application/     # Business logic (services, validators, exceptions)
│   │   │   ├── Features/        # Feature-based organization (Commands/Queries)
│   │   │   ├── Common/          # Shared application logic
│   │   │   └── IGenericRepository.cs
│   │   ├── WBS.Domain/          # Business rules (entities, interfaces, exceptions)
│   │   │   ├── Entities/        # Domain models (Project, Task, WBS)
│   │   │   ├── Enums/           # Domain constants
│   │   │   └── Interfaces/      # Service contracts
│   │   ├── WBS.Infrastructure/  # Data access, external services
│   │   │   ├── Persistence/     # EF Core DbContext, repositories
│   │   │   └── Services/        # External API clients, utilities
│   │   └── WBS.Migrations/      # EF Core database migrations
│   │
│   ├── tests/
│   │   ├── WBS.UnitTests/       # Service layer tests
│   │   └── WBS.IntegrationTests/ # Controller + repository tests
│   │
│   ├── docker-compose.yml       # MariaDB + local dev environment
│   ├── Dockerfile               # Multi-stage build
│   └── .github/workflows/       # CI/CD pipelines
│
├── WBS_FE/                      # React + TypeScript frontend
│   ├── src/
│   │   ├── app.tsx              # Root component (store setup, i18n, routing)
│   │   ├── router.tsx           # React Router config (hash-based)
│   │   │   └── Routes: Auth → Admin (Dashboard, Project, Task, Wiki, etc.)
│   │   ├── services/            # Redux store + API client
│   │   │   ├── global/          # Global state (auth, language, theme)
│   │   │   ├── crud/            # CRUD operations (entity-specific state)
│   │   │   ├── api/             # HTTP client
│   │   │   └── wiki/            # Wiki service
│   │   ├── pages/               # Route components (full page views)
│   │   ├── layouts/             # Auth & Admin layouts
│   │   ├── components/          # Reusable UI components
│   │   ├── interfaces/          # TypeScript types
│   │   ├── utils/               # Helpers, constants
│   │   ├── enums.ts             # Domain enums (status, priority)
│   │   ├── router-links.ts      # Route path constants
│   │   ├── styles.less          # Global styles + Tailwind
│   │   └── vite-env.d.ts        # Vite type declarations
│   │
│   ├── e2e_tests/               # Playwright end-to-end tests
│   │   ├── pages/               # Page object models
│   │   ├── tests/               # Test specs
│   │   └── data/                # Test data
│   │
│   ├── public/
│   │   ├── assets/              # Images, icons
│   │   └── locales/             # i18n JSON files (en, vi, etc.)
│   │
│   ├── docker/                  # Frontend Docker build
│   ├── .husky/                  # Git hooks (pre-commit, pre-push)
│   └── .codecatalyst/           # AWS CodeCatalyst workflows
│
├── docs/
│   ├── maintenance/phase0/      # Phase 0 Evidence Pack
│   ├── architecture/            # Architecture docs (this file + key-flows)
│   ├── standards/               # Coding standards, testing rules
│   └── changes/                 # Ticket-specific specs & plans
│
└── .claude/                     # Claude Code configuration
    ├── CLAUDE.md                # Project constitution
    ├── settings.json            # Deny/ask policies
    └── rules/                   # Safety & style rules
```

---

## 2. Backend Architecture — Clean Architecture Layers

### Layer 1: API Layer (WBS.API)

**Entry Point:** `Program.cs`

**Responsibilities:**
- Bootstrap application (Serilog, DI container, middleware)
- Configure ASP.NET Core pipeline
- Register extension services
- Seed initial data

**Key Flow:**
```
1. Create WebApplicationBuilder
2. Load configuration (appsettings, env vars)
3. Configure Serilog (structured logging + audit logs)
4. Register DI services via AddApiServices()
5. Build WebApplication
6. Seed database via SeedHardDataAsync()
7. Configure middleware pipeline via UseApiPipeline()
8. Run application
```

**Middleware Stack (UseApiPipeline):**
```
HTTP Request
    ↓
[Exception Handler] — Catch & log errors
    ↓
[CORS] — Allow cross-origin requests
    ↓
[Authentication] — Validate JWT token
    ↓
[Authorization] — Check user roles
    ↓
[Request Logging] — Log request details
    ↓
[Controllers] → [Services] → [Repositories]
    ↓
[Audit Logging] — Log sensitive operations
    ↓
HTTP Response
```

**Controllers:** Map HTTP endpoints to application services
- Example: `ProjectController`, `TaskController`, `WorkBreakdownController`

### Layer 2: Application Layer (WBS.Application)

**Responsibilities:**
- Business logic orchestration
- Input validation
- Exception handling
- Feature-based organization

**Structure:**
```
WBS.Application/
├── Features/                    # Feature-based organization
│   ├── Projects/               # Project feature
│   │   ├── Commands/           # Create, Update, Delete
│   │   ├── Queries/            # Get, List, Search
│   │   └── Validators/         # Fluent validation
│   ├── Tasks/                  # Task management
│   ├── WorkBreakdown/          # WBS operations
│   └── Users/                  # User management
├── Common/
│   ├── Behaviors/              # Pipeline behaviors (validation, logging)
│   ├── Exceptions/             # Application-level exceptions
│   └── Mappings/               # AutoMapper profiles
├── Extensions/
├── Helpers/
└── IGenericRepository.cs       # Repository interface contract
```

**Key Patterns:**
- **CQRS (Command Query Responsibility Segregation):** Separate read (queries) from write (commands)
- **Validators:** Fluent validation for all inputs
- **Exceptions:** Custom application exceptions
- **Services:** Business logic encapsulation

### Layer 3: Domain Layer (WBS.Domain)

**Responsibilities:**
- Define domain entities and rules
- No dependencies on external frameworks
- Pure business logic

**Structure:**
```
WBS.Domain/
├── Entities/                    # Domain models
│   ├── Project.cs             # Project entity
│   ├── WorkBreakdownNode.cs    # WBS hierarchical node
│   ├── Task.cs                # Task entity
│   └── User.cs                # User entity
├── Enums/                       # Domain enums
│   ├── TaskStatus
│   ├── Priority
│   └── ProjectStatus
├── Exceptions/                  # Domain exceptions
├── Interfaces/                  # Service contracts
└── Commons/                     # Shared domain logic
```

**Domain Models:**
- **Project:** Container for WBS (name, description, dates, owner)
- **WorkBreakdownNode:** Hierarchical structure (tree, parent/child relationship)
- **Task:** Actionable work items (assigned to, status, due date)
- **User:** Team members (role, permissions)

### Layer 4: Infrastructure Layer (WBS.Infrastructure)

**Responsibilities:**
- Data access (EF Core DbContext)
- Repository pattern implementation
- External service integration

**Structure:**
```
WBS.Infrastructure/
├── Persistence/
│   ├── WbsDbContext.cs        # EF Core DbContext
│   ├── Configurations/         # Entity mappings
│   └── Repositories/           # Generic repository implementation
└── Services/                    # External APIs, utilities
    ├── AuditLogService
    └── EmailService (optional)
```

**Data Access Patterns:**
- **DbContext:** EF Core context with DbSets for each entity
- **Repositories:** Generic CRUD operations + specialized queries
- **Migrations:** Database schema versioning

---

## 3. Frontend Architecture — Redux Store + React Router

### Entry Point: app.tsx

**Initialization Sequence:**
```
1. Extend dayjs with plugins (LocaleData, LocalizedFormat, UTC)
2. Initialize i18next
   ├─ Load locale files from /public/locales/{lang}/{namespace}.json
   ├─ Fallback to English if locale not in localStorage
   └─ Sync HTML lang attribute
3. Wait for DOMContentLoaded event
4. Create Redux store via setupStore()
5. Render React app with:
   ├─ Suspense (fallback: loading spinner)
   ├─ Redux Provider (global state)
   └─ RouterProvider (client-side routing)
```

### Routing: React Router (Hash-based)

**Router Structure:**
```
Routes (/:lang)
├── Root Layout (Configure Ant Design theme, load user role)
│   ├── Auth Routes (redirect if not logged in)
│   │   ├── /en/login          — Login page
│   │   ├── /en/register       — Register page
│   │   ├── /en/forget-password — Password recovery
│   │   └── /en/set-password   — Set new password
│   │
│   └── Admin Layout (sidebar, header, auth check)
│       ├── /en/dashboard      — Dashboard view
│       ├── /en/projects       — Project list & detail
│       ├── /en/tasks          — Task list & detail
│       ├── /en/progress       — Progress tracking
│       ├── /en/gantt          — Gantt chart
│       ├── /en/workload       — Workload view
│       ├── /en/wiki           — Documentation
│       ├── /en/manage-users   — User management
│       ├── /en/approval       — Approval workflow
│       ├── /en/checklist      — Checklist templates
│       ├── /en/log-time       — Time logging
│       ├── /en/notifications  — Notification center
│       └── /en/my-profile     — User profile

Default route: /{lang}
├── If not logged in → redirect to login
└── If logged in → redirect to project list
```

**Lazy Loading:** Routes use `lazy()` for code splitting

### Redux Store Structure

**Root Reducer:**
```
store = {
  global: globalSlice.reducer,    // Global app state
  crud: crudSlice.reducer         // CRUD entity state
}
```

**Global State** (globalSlice):
- User authentication (token, user info, roles)
- Language & theme settings
- Sidebar collapsed state
- Global notifications

**CRUD State** (crudSlice):
- Entity lists (projects, tasks, users)
- Selected entity details
- Loading/error states
- Pagination & filters

### Services Layer

**API Client** (`services/api/`)
- HTTP client setup
- Request/response interceptors
- Token refresh mechanism
- Error handling

**Global Service** (`services/global/`)
- Authentication operations (login, logout, getCurrentRole)
- Language switching
- Theme management

**CRUD Service** (`services/crud/`)
- Entity-specific operations
- List fetching with pagination
- Detail views
- Entity creation/update/deletion

**Wiki Service** (`services/wiki/`)
- Knowledge base operations

### Component Hierarchy

```
<Root> — ConfigProvider (Ant Design theme)
  └─ <Outlet> — Route outlet
      ├─ <AuthLayout> — Auth pages
      │   ├─ <Login>
      │   ├─ <Register>
      │   └─ ...
      │
      └─ <AdminLayout> — Logged-in pages
          ├─ Header (user menu, notifications)
          ├─ Sidebar (navigation)
          ├─ <Outlet> — Page content
          │   ├─ <Dashboard>
          │   ├─ <ProjectList> → <ProjectDetail>
          │   ├─ <TaskList> → <TaskDetail>
          │   └─ ...
          └─ Footer
```

---

## 4. Database Design

### Core Tables

**Projects**
- id (PK, UUID)
- name (VARCHAR 255)
- description (TEXT)
- owner_id (FK → Users)
- status (ENUM: active, archived)
- created_at, updated_at (TIMESTAMP)

**WorkBreakdownNodes** (Hierarchical WBS tree)
- id (PK, UUID)
- project_id (FK → Projects)
- parent_id (FK → self, nullable for root)
- title (VARCHAR 255)
- description (TEXT)
- level (INT — depth in tree)
- order_index (INT — display order)
- created_at, updated_at (TIMESTAMP)

**Tasks**
- id (PK, UUID)
- wbs_node_id (FK → WorkBreakdownNodes)
- title (VARCHAR 255)
- description (TEXT)
- status (ENUM: todo, in_progress, done)
- assigned_to (FK → Users)
- due_date (DATE)
- priority (ENUM: low, medium, high)
- created_at, updated_at (TIMESTAMP)

**Users**
- id (PK, UUID)
- username (VARCHAR 255, unique)
- email (VARCHAR 255, unique)
- password_hash (VARCHAR 255)
- role (ENUM: admin, manager, team_member)
- created_at, updated_at (TIMESTAMP)

**AuditLog** (Auto-populated)
- id (PK, UUID)
- user_id (FK → Users)
- action (VARCHAR: Create, Update, Delete)
- entity_type (VARCHAR)
- entity_id (UUID)
- old_values (JSON)
- new_values (JSON)
- timestamp (TIMESTAMP)

### Key Indexes
```
Projects: idx_owner, idx_status
WorkBreakdownNodes: idx_project_parent, idx_level
Tasks: idx_wbs_node, idx_assigned_to, idx_due_date
AuditLog: idx_user_timestamp, idx_entity
```

---

## 5. Integration Points

### Backend → Database
- **EF Core ORM:** Async queries, LINQ to SQL translation
- **Connection pooling:** MariaDB connection pool
- **Migrations:** EF Core schema versioning

### Backend → Frontend
- **REST API:** JSON endpoints (controller actions)
- **CORS Policy:** Configured for allowed origins
- **Static SPA:** Vite-built React app served from API

### Frontend → Backend
- **HTTP Client:** Axios or native Fetch
- **JWT Token:** Authorization header for authenticated requests
- **Request Interception:** Auto-attach token, handle 401 refresh

### Backend → Logging
- **Serilog:** Structured logging to file system
- **Audit Log:** Separate log file for sensitive operations
- **Log Enrichment:** User ID, Request ID, timestamp

---

## 6. Technology Stack Summary

### Backend
| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Runtime | .NET | 10.0 | Application framework |
| Web Framework | ASP.NET Core | 10.0 | HTTP server |
| ORM | Entity Framework Core | 8+ | Data access |
| Logging | Serilog | 8+ | Structured logging |
| Validation | FluentValidation | Latest | Input validation |
| DI Container | Microsoft DI | Built-in | Service registration |
| API Docs | Swagger/OpenAPI | Built-in | API documentation |

### Frontend
| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| Runtime | Node.js | 18+ | JavaScript runtime |
| Framework | React | 18.2.0 | UI rendering |
| Language | TypeScript | Latest | Type safety |
| Router | React Router | 6+ | Client-side routing |
| State | Redux Toolkit | 2.2.5+ | State management |
| UI Library | Ant Design | 5.17.3+ | Component library |
| CSS | Tailwind CSS | 3.4.1+ | Utility CSS |
| Build Tool | Vite | Latest | Fast bundling |
| Date/Time | Day.js | Latest | Date manipulation |
| i18n | react-i18next | Latest | Internationalization |
| Testing | Vitest + Playwright | Latest | Unit + E2E tests |

### Infrastructure
| Component | Technology | Purpose |
|-----------|-----------|---------|
| Database | MariaDB 11.7.2 | Relational database |
| Containerization | Docker | Application isolation |
| Local Dev | Docker Compose | Multi-container setup |
| CI/CD | GitHub Actions | Automated build & deploy |
| Security Scanning | CodeGuru | Code quality & security |

---

## 7. Quality Attributes

### Performance
- Lazy-load React Router pages (code splitting)
- Virtual scrolling for large lists
- Database query optimization (indexes, eager loading)
- API response caching strategies

### Security
- JWT authentication with expiration
- Role-based access control (RBAC)
- Input validation & sanitization
- SQL injection prevention (EF Core parameterized)
- CORS policy scoped to trusted origins
- Audit logging of sensitive operations
- Password hashing (bcrypt or equivalent)

### Reliability
- Transactional database operations
- Graceful error handling
- Health checks for dependencies
- Connection pooling
- Retry mechanisms for API calls

### Observability
- Structured logging (JSON format)
- Audit trail for compliance
- Request tracing
- Performance metrics (Web Vitals)
- Error reporting

---

## 8. Data Flow Example: Creating a Task

### Sequence

```
1. Frontend: User fills task form
   └─ Form validation via React Hook Form
   └─ Redux: Dispatch createTaskAction()

2. Frontend → Backend: POST /api/tasks (with JWT token)
   └─ Axios interceptor adds Authorization header

3. Backend: API.TaskController.Create()
   └─ Route binding & model validation
   └─ Exception handler ready

4. Backend: Application.TaskService.CreateTask()
   └─ Business logic validation
   └─ Check user permissions
   └─ Check WBS node exists

5. Backend: Domain validation
   └─ Task aggregate root validates state

6. Backend: Infrastructure.TaskRepository.AddAsync()
   └─ EF Core tracks entity changes

7. Backend: DbContext.SaveChangesAsync()
   └─ Generate SQL INSERT
   └─ MariaDB transaction

8. Backend: AuditLogService logs operation
   └─ Write to audit log file

9. Backend: Return JSON response
   └─ Task ID, created_at, etc.

10. Frontend: Redux action completes
    └─ Update CRUD store with new task
    └─ Show success notification
    └─ Refresh task list view
```

---

## 9. Development Workflow

### Local Setup
```bash
# Backend
cd WBS_BE
dotnet build
dotnet run  # or debug in IDE

# Frontend
cd WBS_FE
npm install
npm run dev  # Vite HMR on localhost:5173

# Database
docker-compose up  # MariaDB on localhost:3306
```

### Common Commands
```bash
# Backend
dotnet build
dotnet test
dotnet ef migrations add MigrationName
dotnet ef database update

# Frontend
npm run build
npm run test
npm run lint
npm run preview
```

---

## 10. Next Steps (Phase 0-B)

- **key-flows.md:** Detailed sequence diagrams for critical flows
- **standards/:** Coding standards, testing strategy, security checklist
- **rules/:** Claude Code safety rules for development

---

**Last Updated:** 2026-04-01  
**Evidence Source:** Phase 0-B Step 1 (`/setup.arch`)
