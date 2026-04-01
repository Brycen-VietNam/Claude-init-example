# Coding Standards

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Stack:** C#/.NET 10.0 (Backend) + TypeScript/React (Frontend)

---

## Backend Coding Standards (C#/.NET 10.0)

### 1. Project Structure & Organization

**Folder Organization** (Clean Architecture)
```
WBS_BE/src/
├── WBS.API/              # API layer (controllers, middleware)
├── WBS.Application/      # Business logic (services, validators, DTOs)
├── WBS.Domain/           # Business rules (entities, interfaces)
└── WBS.Infrastructure/   # Data access, external services
```

**File Naming Conventions**
- **Class names:** PascalCase (e.g., `ProjectService`, `WorkBreakdownNode`)
- **Interface names:** IPascalCase (e.g., `IProjectService`, `IRepository<T>`)
- **File names:** Match class name (e.g., `ProjectService.cs`, `IProjectService.cs`)
- **Enum names:** PascalCase singular (e.g., `TaskStatus`, `Priority`)
- **Properties/Methods:** PascalCase (e.g., `GetProjectById()`, `ProjectName`)
- **Private fields:** _camelCase (e.g., `_logger`, `_context`)
- **Parameters:** camelCase (e.g., `projectId`, `taskTitle`)

### 2. Code Style & Formatting

**General Rules**
- **Language:** English for all code (classes, methods, properties, comments)
- **Indentation:** 4 spaces (configure in IDE)
- **Line length:** Prefer <= 120 characters, but not strict
- **Braces:** Allman style (opening brace on new line)

```csharp
// ✅ CORRECT
public class ProjectService
{
    public async Task<ProjectDto> CreateProjectAsync(CreateProjectCommand cmd)
    {
        // Implementation
    }
}

// ❌ AVOID
public class ProjectService {
    public async Task<ProjectDto> CreateProjectAsync(CreateProjectCommand cmd) {
        // Implementation
    }
}
```

**Async/Await**
- All I/O operations (database, HTTP) must be async
- Method names ending in `Async` (e.g., `GetProjectAsync()`, `SaveChangesAsync()`)
- Always use `await` instead of `.Result` or `.Wait()`

```csharp
// ✅ CORRECT
public async Task<Project> GetProjectAsync(Guid id)
{
    return await _context.Projects.FindAsync(id);
}

// ❌ AVOID
public Project GetProject(Guid id)
{
    return _context.Projects.FindAsync(id).Result;  // Blocks thread!
}
```

### 3. Class & Method Guidelines

**Class Design**
- **Single Responsibility:** Each class has one reason to change
- **Dependency Injection:** All dependencies injected via constructor
- **Immutability:** Properties immutable when possible (readonly, init)

```csharp
public class ProjectService
{
    private readonly IProjectRepository _repository;
    private readonly IAuditLogService _auditLog;

    public ProjectService(IProjectRepository repository, IAuditLogService auditLog)
    {
        _repository = repository;
        _auditLog = auditLog;
    }
}
```

**Method Design**
- **Return types:** Use explicit types, not `dynamic`
- **Optional parameters:** Use nullable types (`?`) instead of overloads
- **Exception handling:** Throw custom domain exceptions, catch only at boundaries
- **Validation:** Validate inputs at method start, throw `ArgumentException` for null/invalid

```csharp
public async Task<ProjectDto> UpdateProjectAsync(Guid id, UpdateProjectCommand cmd)
{
    if (id == Guid.Empty) throw new ArgumentException("Invalid project ID");
    if (cmd == null) throw new ArgumentNullException(nameof(cmd));

    var project = await _repository.GetAsync(id);
    if (project == null) throw new ProjectNotFoundException(id);

    // Implementation
}
```

### 4. Entity & Domain Model Design

**Domain Entities**
- Place business logic (validation, state transitions) in domain entities
- Entities should be `sealed` or explicitly inheritable
- Use `init` for mandatory properties, `set` only when necessary

```csharp
public sealed class Project
{
    public Guid Id { get; init; }
    public string Name { get; set; }
    public string Description { get; set; }
    public ProjectStatus Status { get; set; }
    public DateTime CreatedAt { get; init; }
    public DateTime? UpdatedAt { get; set; }

    // Domain logic
    public void ChangeStatus(ProjectStatus newStatus)
    {
        if (!CanChangeStatus(newStatus))
            throw new InvalidStatusTransitionException(Status, newStatus);
        
        Status = newStatus;
        UpdatedAt = DateTime.UtcNow;
    }

    private bool CanChangeStatus(ProjectStatus newStatus) => true; // Implementation
}
```

### 5. Error Handling & Logging

**Custom Exceptions** (Domain Layer)
```csharp
public sealed class ProjectNotFoundException : DomainException
{
    public ProjectNotFoundException(Guid id) 
        : base($"Project with ID {id} not found") { }
}

public sealed class InvalidStatusTransitionException : DomainException
{
    public InvalidStatusTransitionException(ProjectStatus from, ProjectStatus to)
        : base($"Cannot transition from {from} to {to}") { }
}
```

**Logging** (Using Serilog)
```csharp
_logger.LogInformation("Creating project: {@Command}", cmd);
_logger.LogError(ex, "Failed to create project: {@Project}", project);
_logger.LogWarning("Project {ProjectId} status changed from {OldStatus} to {NewStatus}", 
    id, oldStatus, newStatus);
```

### 6. Data Access (EF Core)

**DbContext Usage**
- Use `DbContext` only in Infrastructure layer
- Queries should be in repositories, not scattered in controllers/services
- Use LINQ to SQL (avoid `.ToList()` then filtering)

```csharp
// ✅ CORRECT - Query in repository
public async Task<List<Project>> GetActiveProjectsAsync()
{
    return await _context.Projects
        .Where(p => p.Status == ProjectStatus.Active)
        .OrderBy(p => p.CreatedAt)
        .ToListAsync();
}

// ❌ AVOID - Filtering in memory
public async Task<List<Project>> GetActiveProjectsAsync()
{
    var all = await _context.Projects.ToListAsync();  // Load all!
    return all.Where(p => p.Status == ProjectStatus.Active).ToList();
}
```

**Migrations**
- Use EF Core migrations for schema changes
- Naming: `Add{Feature}` (e.g., `AddProjectTable`, `AddAuditLog`)
- Always test migrations: `dotnet ef database update` locally

### 7. DTOs & Mapping

**Data Transfer Objects** (Application Layer)
```csharp
public record CreateProjectCommand(string Name, string Description);

public record ProjectDto(
    Guid Id,
    string Name,
    string Description,
    ProjectStatus Status,
    DateTime CreatedAt);
```

**AutoMapper Configuration**
```csharp
public class MappingProfile : Profile
{
    public MappingProfile()
    {
        CreateMap<Project, ProjectDto>();
        CreateMap<CreateProjectCommand, Project>();
    }
}
```

---

## Frontend Coding Standards (TypeScript/React)

### 1. File Organization

**Folder Structure**
```
WBS_FE/src/
├── components/          # Reusable UI components
├── pages/               # Route components (full pages)
├── layouts/             # Layout components (Auth, Admin)
├── services/            # API client, Redux, utilities
├── interfaces/          # TypeScript types & interfaces
├── utils/               # Helper functions
├── enums.ts             # Domain enums
├── router.tsx           # React Router config
├── app.tsx              # Root component
└── styles.less          # Global styles
```

**File Naming**
- **Components:** PascalCase with `.tsx` (e.g., `ProjectList.tsx`, `TaskCard.tsx`)
- **Utilities:** camelCase with `.ts` (e.g., `formatDate.ts`, `constants.ts`)
- **Enums:** PascalCase with `.ts` (e.g., `TaskStatus.ts`)
- **Redux slices:** camelCase with `Slice.ts` suffix (e.g., `crudSlice.ts`, `globalSlice.ts`)

### 2. Component Style

**Functional Components with Hooks**
```typescript
// ✅ CORRECT
import React from 'react';
import { useAppDispatch, useTypedSelector } from '@/services';

interface ProjectListProps {
  onSelect?: (id: string) => void;
}

export const ProjectList: React.FC<ProjectListProps> = ({ onSelect }) => {
  const dispatch = useAppDispatch();
  const projects = useTypedSelector(state => state.crud.projects);

  return (
    <div className="project-list">
      {projects.map(p => (
        <div key={p.id} onClick={() => onSelect?.(p.id)}>
          {p.name}
        </div>
      ))}
    </div>
  );
};

export default ProjectList;
```

**Props Typing**
- Always define props interface
- Use optional chaining for callbacks (`onSelect?.()`)
- Avoid `any` type, use `unknown` if necessary and narrow

### 3. Naming Conventions

**TypeScript**
- **Interfaces:** PascalCase (e.g., `Project`, `TaskStatus`)
- **Types:** PascalCase (e.g., `ProjectDTO`, `ApiResponse<T>`)
- **Enums:** PascalCase singular (e.g., `TaskStatus`, `Priority`)
- **Functions:** camelCase (e.g., `formatDate()`, `calculateProgress()`)
- **Variables:** camelCase (e.g., `const projectId = '...'`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `const MAX_RETRIES = 3`)

```typescript
// ✅ CORRECT
interface ProjectDTO {
  id: string;
  name: string;
  status: TaskStatus;
}

enum TaskStatus {
  Todo = 'todo',
  InProgress = 'in_progress',
  Done = 'done',
}

const MAX_PROJECT_NAME_LENGTH = 255;

function formatDate(date: Date): string {
  return date.toISOString();
}
```

### 4. State Management (Redux)

**Redux Slice Pattern**
```typescript
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface ProjectState {
  items: ProjectDTO[];
  selected: ProjectDTO | null;
  loading: boolean;
  error: string | null;
}

const initialState: ProjectState = {
  items: [],
  selected: null,
  loading: false,
  error: null,
};

export const projectSlice = createSlice({
  name: 'projects',
  initialState,
  reducers: {
    setProjects: (state, action: PayloadAction<ProjectDTO[]>) => {
      state.items = action.payload;
    },
    selectProject: (state, action: PayloadAction<ProjectDTO>) => {
      state.selected = action.payload;
    },
  },
});
```

### 5. Async Operations

**API Calls via Redux Thunk** (Optional but Recommended)
```typescript
export const fetchProjects = createAsyncThunk(
  'projects/fetch',
  async (_, { rejectWithValue }) => {
    try {
      const response = await api.get<ProjectDTO[]>('/api/projects');
      return response.data;
    } catch (error) {
      return rejectWithValue('Failed to fetch projects');
    }
  }
);
```

**Handling Loading & Error States**
```typescript
const projects = useTypedSelector(state => state.projects);

if (projects.loading) return <Spin />;
if (projects.error) return <Alert message={projects.error} type="error" />;
return <ProjectList projects={projects.items} />;
```

### 6. Styling

**Tailwind CSS + Less**
- Use Tailwind utility classes for common styles (margin, padding, flexbox)
- Use Less variables/mixins for complex or repeated styles
- Component-scoped styles in `.module.less` files (optional)

```typescript
// ✅ CORRECT - Tailwind
<div className="flex items-center justify-between p-4 rounded-lg border border-gray-200">
  <h2 className="text-lg font-semibold">{title}</h2>
</div>

// ✅ CORRECT - Less for complex styles
<div className={styles.projectCard}>
  {/* Content */}
</div>

/* In styles.module.less */
.projectCard {
  @primary-color: #1890ff;
  border-left: 4px solid @primary-color;
  
  &:hover {
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  }
}
```

### 7. Error Handling

**HTTP Error Handling**
```typescript
try {
  const response = await api.post('/api/projects', newProject);
  dispatch(createProjectSuccess(response.data));
} catch (error) {
  if (axios.isAxiosError(error)) {
    const status = error.response?.status;
    const message = error.response?.data?.message || 'Unknown error';
    
    if (status === 400) {
      // Validation error
      showValidationErrors(error.response.data.errors);
    } else if (status === 401) {
      // Unauthorized
      redirectToLogin();
    } else if (status >= 500) {
      // Server error
      message.error('Something went wrong. Please try again.');
    }
  }
}
```

### 8. Comments & Documentation

**When to Comment**
- **Non-obvious logic:** Explain the "why", not the "what"
- **Workarounds:** Document why something unusual is necessary
- **Avoid:** Comments for obvious code

```typescript
// ✅ GOOD - Explains why
// Filter archived projects because they shouldn't appear in the active list
const activeProjects = projects.filter(p => p.status !== ProjectStatus.Archived);

// ❌ BAD - Obvious
// Loop through projects
projects.forEach(p => {
  // ...
});
```

### 9. Testing Strategy

See `testing.md` for detailed testing standards.

---

## Shared Standards (Both Backend & Frontend)

### 1. Code Review Checklist
- [ ] Does the code follow the naming conventions?
- [ ] Are error cases handled?
- [ ] Are there any performance concerns (N+1 queries, unnecessary re-renders)?
- [ ] Is the code testable?
- [ ] Does it follow the architecture layers?

### 2. Commit Messages
Format: `type: description`

Examples:
- `feat: add project creation endpoint`
- `fix: handle null reference in ProjectService`
- `refactor: extract ProjectValidator to separate class`
- `docs: update architecture documentation`
- `test: add integration tests for ProjectController`

### 3. Documentation
- Inline comments for non-obvious logic
- API documentation (Swagger/OpenAPI for backend)
- Architecture decisions in CLAUDE.md or ADR files

---

**Last Updated:** 2026-04-01  
**Evidence Source:** Phase 0-B Step 3 (`/setup.standards`)

<!-- Standards: Coding.md | Templates: spec-pack, impl-plan, review-checklist, phase0-plan, CLAUDE, settings -->
