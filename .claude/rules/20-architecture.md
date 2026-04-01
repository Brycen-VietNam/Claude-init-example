# Architecture Rules — WBS-TOOL

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Based on:** docs/architecture/overview.md, docs/standards/coding.md

---

## Architectural Principles

### Clean Architecture Layers (Backend)

**DO NOT MIX LAYERS:**
```
API Layer (Controllers, Middleware)
    ↓ depends on
Application Layer (Services, Validators, DTOs)
    ↓ depends on
Domain Layer (Entities, Interfaces, Exceptions)
    ↓ depends on
Infrastructure Layer (EF Core, Repositories)
```

**Rules:**
1. **API Layer** → Only controllers, middleware, exception handlers
2. **Application Layer** → Business logic, validators, command/query handlers
3. **Domain Layer** → Business rules, NO external dependencies
4. **Infrastructure Layer** → Data access, EF Core, repositories

**Violation Example:**
```csharp
// ❌ WRONG - EF Core in service (leaks infrastructure)
public class ProjectService
{
    public void Create(Project p)
    {
        _context.Projects.Add(p);
        _context.SaveChanges(); // Infrastructure detail!
    }
}

// ✅ CORRECT - Service depends on repository abstraction
public class ProjectService
{
    public async Task<Project> CreateAsync(Project p)
    {
        await _repository.AddAsync(p); // Abstraction
    }
}
```

---

### Frontend Architecture (React + Redux)

**Component Hierarchy:**
```
App
├── Pages (full page routes)
│   ├── ProjectPage
│   └── TaskPage
├── Components (reusable UI)
│   ├── ProjectList
│   └── TaskForm
├── Services (Redux, API)
│   ├── Store (Redux slices)
│   └── API client
└── Utils (helpers)
```

**Data Flow:**
```
User Action
    ↓
Component dispatches Redux action
    ↓
Reducer updates state
    ↓
Component re-renders via useSelector
```

**DO NOT:**
- Pass props 5+ levels deep → Use Redux instead
- Store API responses in useState → Use Redux
- Make API calls in useEffect without cleanup → Add cleanup function

---

## Backend Architecture Rules

### 1. Dependency Injection (DI)

**MUST:** Inject all dependencies via constructor
```csharp
public class ProjectService
{
    private readonly IProjectRepository _repository;
    private readonly IAuditLogService _auditLog;
    private readonly ILogger<ProjectService> _logger;

    public ProjectService(
        IProjectRepository repository,
        IAuditLogService auditLog,
        ILogger<ProjectService> logger)
    {
        _repository = repository;
        _auditLog = auditLog;
        _logger = logger;
    }
}
```

**NEVER:** Hard-code dependencies
```csharp
// ❌ WRONG
var repo = new ProjectRepository(); // Can't mock in tests!

// ✅ CORRECT - Inject from DI container
```

### 2. Repository Pattern

**Repository responsibilities:**
- Abstract data access (queries, commands)
- Handle EF Core DbContext
- Return domain objects (not DTOs from repo)

```csharp
public interface IProjectRepository
{
    Task<Project?> GetByIdAsync(Guid id);
    Task<List<Project>> GetAllActiveAsync();
    Task AddAsync(Project project);
    Task SaveChangesAsync();
}
```

**NEVER:**
- Expose DbContext in services
- Do complex queries outside repository
- Mix business logic with data access

### 3. Service Layer

**Service responsibilities:**
- Business logic orchestration
- Input validation
- Exception handling
- Calling repositories
- Logging

```csharp
public async Task<ProjectDto> CreateProjectAsync(CreateProjectCommand cmd)
{
    // 1. Validate
    if (string.IsNullOrEmpty(cmd.Name))
        throw new ArgumentException("Name required");

    // 2. Create domain object
    var project = new Project { Name = cmd.Name };

    // 3. Business logic
    if (await ProjectAlreadyExists(cmd.Name))
        throw new DuplicateProjectException(cmd.Name);

    // 4. Persist
    await _repository.AddAsync(project);

    // 5. Audit
    await _auditLog.LogAsync(userId, "Create", "Project", project.Id);

    // 6. Return DTO
    return _mapper.Map<ProjectDto>(project);
}
```

### 4. Domain Entities

**Domain entity responsibilities:**
- Encapsulate business rules
- Validate state transitions
- No external dependencies

```csharp
public sealed class Project
{
    public Guid Id { get; init; }
    public string Name { get; set; }
    public ProjectStatus Status { get; set; }

    // Business rule: enforce status transitions
    public void ChangeStatus(ProjectStatus newStatus)
    {
        if (!CanTransition(Status, newStatus))
            throw new InvalidStatusTransitionException(Status, newStatus);
        Status = newStatus;
    }

    private static bool CanTransition(ProjectStatus from, ProjectStatus to)
    {
        return (from, to) switch
        {
            (ProjectStatus.Active, ProjectStatus.Archived) => true,
            (ProjectStatus.Archived, ProjectStatus.Active) => true,
            _ => false
        };
    }
}
```

---

## Frontend Architecture Rules

### 1. Redux Store Organization

**Store structure:**
```typescript
store = {
  global: {           // Global app state
    auth: { user, token, permissions }
    theme: 'light' | 'dark'
    language: 'en' | 'vi'
  },
  crud: {             // Entity CRUD state
    entities: {
      projects: { items, selected, loading, error }
      tasks: { items, selected, loading, error }
    }
  }
}
```

**MUST:** Use Redux Toolkit slices
```typescript
export const projectSlice = createSlice({
  name: 'projects',
  initialState: { items: [], selected: null },
  reducers: {
    setProjects: (state, action) => { state.items = action.payload; },
  },
});
```

**NEVER:** Mutate state directly (Redux Immer prevents this with Toolkit)

### 2. Component Composition

**Smart vs Dumb Components:**
```typescript
// ✅ Smart component (connects to Redux)
export const ProjectListContainer = () => {
  const dispatch = useAppDispatch();
  const projects = useTypedSelector(state => state.crud.projects.items);

  return <ProjectList projects={projects} onSelect={handleSelect} />;
};

// ✅ Dumb component (receives props only)
interface ProjectListProps {
  projects: ProjectDTO[];
  onSelect: (id: string) => void;
}

export const ProjectList: React.FC<ProjectListProps> = ({ projects, onSelect }) => {
  return <div>{/* Render */}</div>;
};
```

**NEVER:** Mix Redux dispatch logic in dumb components

### 3. API Client Pattern

**Centralized API calls:**
```typescript
// ✅ CORRECT - API client in services/
export const projectApi = {
  getAll: () => fetch('/api/projects').then(r => r.json()),
  create: (data) => fetch('/api/projects', { method: 'POST', body: JSON.stringify(data) }),
};

// In component:
dispatch(fetchProjects());  // Redux Thunk handles API call
```

**NEVER:** Make fetch/axios calls directly in components

### 4. Routing Structure

**Route organization:**
```typescript
const routes = [
  {
    path: '/:lang',
    Component: Root,
    children: [
      {
        path: '/:lang',
        Component: AuthLayout,
        children: [
          { path: '/:lang/login', Component: LoginPage },
        ]
      },
      {
        path: '/:lang',
        Component: AdminLayout,
        children: [
          { path: '/:lang/projects', Component: lazy(() => import('@/pages/project')) },
        ]
      }
    ]
  }
];
```

**MUST:** Use lazy loading for route components (code splitting)

---

## Database Schema Rules

### Entity Relationships

**Hierarchy (WBS Tree):**
```sql
WorkBreakdownNodes
├── id (PK, UUID)
├── project_id (FK → Projects)
├── parent_id (FK → self, nullable for root)
└── level (depth tracking)

Indexes:
- idx_project_parent on (project_id, parent_id)  -- For tree traversal
- idx_level on (project_id, level)                -- For query optimization
```

**Task Association:**
```sql
Tasks
├── id (PK)
├── wbs_node_id (FK → WorkBreakdownNodes)  -- Links task to WBS
├── assigned_to (FK → Users)
└── ...

Index:
- idx_wbs_node on (wbs_node_id, status)  -- For task queries by node
```

### Query Optimization Rules

1. **MUST:** Use indexes for filtered columns
2. **MUST:** Use eager loading (`.Include()` in EF Core)
3. **NEVER:** N+1 queries (load list then items individually)
4. **NEVER:** `.ToList()` before filtering

```csharp
// ✅ CORRECT - Eager load in one query
var projects = await _context.Projects
    .Include(p => p.Tasks)
    .Where(p => p.Status == ProjectStatus.Active)
    .ToListAsync();

// ❌ WRONG - N+1 queries
var projects = await _context.Projects.ToListAsync();  // 1 query
foreach (var p in projects)
{
    var tasks = await _context.Tasks
        .Where(t => t.ProjectId == p.Id)
        .ToListAsync();  // N queries (one per project!)
}
```

---

## Cross-Cutting Concerns

### Logging & Observability

**Structured logging (Serilog):**
```csharp
_logger.LogInformation("Creating project {@Command}", cmd);
_logger.LogError(ex, "Failed to create project for user {UserId}", userId);
```

**Audit logging:**
```csharp
await _auditLog.LogAsync(userId, "Update", "Task", taskId, oldValues, newValues);
```

### Exception Handling

**Global exception handler middleware:**
```csharp
public async Task InvokeAsync(HttpContext context)
{
    try
    {
        await _next(context);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Unhandled exception");
        // Return error response to client
    }
}
```

**NEVER:** Swallow exceptions
```csharp
// ❌ WRONG
try { /* code */ } catch { }  // Silent failure!

// ✅ CORRECT
try { /* code */ }
catch (SpecificException ex)
{
    _logger.LogError(ex, "Expected error");
    throw;  // Re-throw or handle explicitly
}
```

---

## Code Review Checklist (Architecture)

- [ ] Dependencies flow downward (API → App → Domain ← Infrastructure)
- [ ] No circular dependencies
- [ ] DTOs not mixed with domain entities
- [ ] Repositories abstract data access (no DbContext leakage)
- [ ] Services contain business logic (not controllers or entities)
- [ ] Frontend components properly organized (smart vs dumb)
- [ ] Redux used for shared state (not local useState for shared data)
- [ ] Database queries optimized (eager load, indexed)
- [ ] No N+1 queries
- [ ] Async/await used consistently

---

**Last Updated:** 2026-04-01  
**Evidence Source:** docs/architecture/overview.md, docs/standards/coding.md

<!-- Rules: 20-architecture.md | Standards: docs/architecture/, docs/standards/coding.md -->
