# Style Rules — WBS-TOOL

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Based on:** docs/standards/coding.md

---

## Code Style Requirements

### Language & Naming

1. **Code Language: English**
   - All identifiers, comments, commit messages in English
   - Class names, methods, properties: PascalCase
   - Local variables, parameters, private fields: camelCase
   - Constants: UPPER_SNAKE_CASE

2. **File Naming (Backend C#)**
   - Class files: Match class name (e.g., `ProjectService.cs`)
   - Interface files: `IProjectService.cs` (I prefix)
   - Enum files: `TaskStatus.cs`

3. **File Naming (Frontend TypeScript)**
   - Components: PascalCase + `.tsx` (e.g., `ProjectList.tsx`)
   - Utilities: camelCase + `.ts` (e.g., `formatDate.ts`)
   - Redux: `<name>Slice.ts` (e.g., `globalSlice.ts`)

---

## Formatting Rules

### General
- **Indentation:** 4 spaces (not tabs)
- **Line length:** Prefer <= 120 characters
- **Braces:** Allman style (opening brace on new line for classes/methods)

**Example:**
```csharp
public class ProjectService
{
    public async Task<ProjectDto> GetAsync(Guid id)
    {
        // Implementation
    }
}
```

### Async/Await Pattern
- **MUST:** Use async/await for all I/O operations
- **MUST:** Method names ending in `Async` (e.g., `GetProjectAsync()`)
- **NEVER:** Use `.Result` or `.Wait()` (causes blocking)

**Example:**
```csharp
// ✅ CORRECT
public async Task<Project> GetProjectAsync(Guid id)
{
    return await _context.Projects.FindAsync(id);
}

// ❌ WRONG
var project = await GetProjectAsync(id).Result; // Blocks!
```

### Comments
- **DO:** Explain "why", not "what"
- **DO:** Document non-obvious logic
- **AVOID:** Comments for obvious code

**Example:**
```typescript
// ✅ GOOD
// Filter archived projects because they shouldn't appear in the active list
const active = projects.filter(p => p.status !== 'archived');

// ❌ BAD
// Loop through projects
projects.forEach(p => { });
```

---

## Backend Code Style (C#)

### Classes & Interfaces
- **Immutability:** Use `readonly` fields, `init` properties
- **Access:** Prefer explicit access modifiers
- **Sealing:** Consider `sealed` for concrete classes

```csharp
public sealed class Project
{
    public Guid Id { get; init; }
    public string Name { get; set; }
    private readonly ILogger _logger;
}
```

### Null Handling
- Use nullable reference types: `string?`, `Project?`
- Validate inputs: throw `ArgumentException` for null/invalid

```csharp
public void SetName(string? name)
{
    if (string.IsNullOrEmpty(name))
        throw new ArgumentException("Name required", nameof(name));
}
```

### Exception Handling
- Throw specific exceptions (not generic `Exception`)
- Custom domain exceptions for business logic failures

```csharp
if (!project.CanChangeStatus(newStatus))
    throw new InvalidStatusTransitionException(from, to);
```

---

## Frontend Code Style (TypeScript/React)

### Component Files
- Use functional components with hooks
- Always define `props` interface
- Use `React.FC<Props>` type annotation

```typescript
interface ProjectListProps {
  projects: ProjectDTO[];
  onSelect?: (id: string) => void;
}

export const ProjectList: React.FC<ProjectListProps> = ({ projects, onSelect }) => {
  // Implementation
};
```

### Type Safety
- **NEVER:** Use `any`
- **USE:** Specific types or `unknown` (with type narrowing)
- **USE:** `as const` for literal types

```typescript
// ✅ CORRECT
type TaskStatus = 'todo' | 'in_progress' | 'done';
const status: TaskStatus = 'todo';

// ❌ AVOID
const status: any = 'todo'; // Loses type safety
```

### Null & Undefined
- Use optional chaining: `obj?.property`
- Use nullish coalescing: `value ?? defaultValue`
- Don't mix with logical AND

```typescript
// ✅ CORRECT
const name = user?.profile?.name ?? 'Anonymous';
return <button onClick={onSelect?.()}>{label}</button>;

// ❌ AVOID
const name = user && user.profile && user.profile.name; // Verbose
```

---

## Formatting Tools

### Backend (C#)
- **Linter:** StyleCop / roslyn analyzers
- **Formatter:** CSharpier or IDE built-in
- **Config:** `.editorconfig` in repo root

### Frontend (TypeScript/React)
- **Linter:** ESLint
- **Formatter:** Prettier
- **Config:** `.prettierrc`, `.eslintrc.json` in repo root

**Command:**
```bash
# Backend
dotnet format

# Frontend
npm run lint
npm run format
```

---

## Commit Message Format

**Format:** `type: description`

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `refactor:` Code restructure (no behavior change)
- `docs:` Documentation
- `test:` Test additions/changes
- `chore:` Dependency updates, tooling

**Examples:**
```
feat: add project creation API endpoint
fix: handle null reference in ProjectService
refactor: extract validation to ProjectValidator
docs: update architecture documentation
test: add integration tests for ProjectController
```

---

## Code Review Checklist (Style)

- [ ] Names are clear and follow conventions (PascalCase, camelCase)
- [ ] No single-letter variables (except loop counters)
- [ ] Comments explain "why", not "what"
- [ ] No hardcoded magic numbers (use constants)
- [ ] Async/await used for I/O (no `.Result` or `.Wait()`)
- [ ] Consistent indentation (4 spaces)
- [ ] Line length reasonable (< 120 chars preferred)
- [ ] No trailing whitespace
- [ ] Linter passes (StyleCop, ESLint)

---

**Last Updated:** 2026-04-01  
**Evidence Source:** docs/standards/coding.md

<!-- Rules: 10-style.md | Standards: docs/standards/coding.md -->
