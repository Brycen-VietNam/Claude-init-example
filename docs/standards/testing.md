# Testing Standards

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Testing Frameworks:** xUnit + Moq (Backend), Vitest + Playwright (Frontend)

---

## Backend Testing Standards (C#/.NET)

### 1. Test Project Structure

**Organization**
```
WBS_BE/tests/
├── WBS.UnitTests/           # Service layer unit tests
│   ├── Application/
│   │   ├── ProjectServiceTests.cs
│   │   └── TaskServiceTests.cs
│   └── Domain/
│       └── ProjectTests.cs
│
└── WBS.IntegrationTests/    # Controller + DB integration tests
    ├── Controllers/
    │   ├── ProjectControllerTests.cs
    │   └── TaskControllerTests.cs
    ├── Repositories/
    │   └── ProjectRepositoryTests.cs
    ├── appsettings.Test.json    # Test DB config
    └── TestDbContextFactory.cs
```

### 2. Unit Tests (Services & Domain Logic)

**Test Naming Convention**
```
{MethodUnderTest}_{Scenario}_{ExpectedResult}
```

Examples:
- `CreateProject_ValidInput_ReturnsProjectDto`
- `UpdateProjectStatus_InvalidTransition_ThrowsException`
- `GetActiveProjects_NoProjects_ReturnsEmptyList`

**Test Structure** (Arrange-Act-Assert)
```csharp
[Fact]
public async Task CreateProject_ValidInput_ReturnsProjectDto()
{
    // Arrange
    var command = new CreateProjectCommand("Test Project", "Description");
    var mockRepository = new Mock<IProjectRepository>();
    var service = new ProjectService(mockRepository.Object);

    // Act
    var result = await service.CreateProjectAsync(command);

    // Assert
    Assert.NotNull(result);
    Assert.Equal("Test Project", result.Name);
    mockRepository.Verify(r => r.AddAsync(It.IsAny<Project>()), Times.Once);
}
```

**What to Test**
- ✅ Happy path (valid inputs)
- ✅ Edge cases (empty strings, null, boundaries)
- ✅ Error cases (invalid inputs, exceptions)
- ✅ State transitions (status changes)
- ✅ Business rules (domain constraints)

**What NOT to Test**
- ❌ Trivial getters/setters
- ❌ Third-party library functionality
- ❌ Framework features (unless custom)

### 3. Integration Tests (Controllers & Repositories)

**Test Database Setup**
```csharp
public class TestDbContextFactory
{
    public static WbsDbContext CreateContext()
    {
        var options = new DbContextOptionsBuilder<WbsDbContext>()
            .UseInMemoryDatabase(Guid.NewGuid().ToString())
            .Options;
        return new WbsDbContext(options);
    }
}

[Fact]
public async Task ProjectController_Create_ValidInput_Returns201()
{
    // Arrange
    var context = TestDbContextFactory.CreateContext();
    var repository = new ProjectRepository(context);
    var service = new ProjectService(repository);
    var controller = new ProjectController(service);

    var command = new CreateProjectCommand("Test", "Desc");

    // Act
    var result = await controller.Create(command);

    // Assert
    Assert.IsType<CreatedAtActionResult>(result);
    Assert.Equal(201, ((CreatedAtActionResult)result).StatusCode);
}
```

**Integration Test Scope**
- ✅ Full request → response flow
- ✅ Database I/O (inserts, queries, updates)
- ✅ Middleware (exception handling, logging)
- ✅ API contract (HTTP status codes, response format)

### 4. Mocking Strategy

**Mock External Dependencies**
```csharp
// ✅ CORRECT - Mock external service
var mockEmailService = new Mock<IEmailService>();
mockEmailService
    .Setup(s => s.SendEmailAsync(It.IsAny<string>()))
    .ReturnsAsync(true);

var service = new ProjectService(repo, mockEmailService.Object);
```

**Use Real Database for Integration Tests**
```csharp
// ✅ CORRECT - Real DB in integration tests
var context = TestDbContextFactory.CreateContext();
var repository = new ProjectRepository(context);

// Add real test data
context.Projects.Add(new Project { Id = Guid.NewGuid(), Name = "Test" });
await context.SaveChangesAsync();
```

### 5. Test Data & Fixtures

**Factory Pattern for Test Data**
```csharp
public static class ProjectFactory
{
    public static Project CreateProject(string name = "Test Project")
    {
        return new Project
        {
            Id = Guid.NewGuid(),
            Name = name,
            Status = ProjectStatus.Active,
            CreatedAt = DateTime.UtcNow,
        };
    }
}

// Usage
var project = ProjectFactory.CreateProject("My Project");
```

**Test Fixtures for Setup/Teardown**
```csharp
public class ProjectRepositoryTests : IAsyncLifetime
{
    private WbsDbContext _context = null!;
    private ProjectRepository _repository = null!;

    public async Task InitializeAsync()
    {
        _context = TestDbContextFactory.CreateContext();
        _repository = new ProjectRepository(_context);
    }

    public async Task DisposeAsync()
    {
        await _context.DisposeAsync();
    }
}
```

### 6. Running Tests

**CLI Commands**
```bash
# Run all tests
dotnet test

# Run specific test class
dotnet test --filter "FullyQualifiedName~ProjectServiceTests"

# Run with code coverage
dotnet test /p:CollectCoverage=true

# Watch mode (rerun on file change)
dotnet watch test
```

### 7. Test Coverage Goals

**Targets**
- **Critical paths (auth, transactions):** >= 90% coverage
- **Business logic (services, domain):** >= 80% coverage
- **Infrastructure (repos, EF Core):** >= 70% coverage
- **Controllers:** >= 60% coverage (mostly done by integration tests)

---

## Frontend Testing Standards (TypeScript/React)

### 1. Test Structure

**File Organization**
```
WBS_FE/src/
├── components/
│   ├── ProjectList.tsx
│   ├── ProjectList.test.tsx    # Co-located tests
│   └── __tests__/              # Alternative: centralized
├── utils/
│   ├── formatDate.ts
│   └── formatDate.test.ts
└── pages/
    ├── ProjectPage.tsx
    └── ProjectPage.test.tsx
```

### 2. Unit Tests (Components & Utilities)

**Testing Library Best Practices**
```typescript
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ProjectList } from './ProjectList';

describe('ProjectList', () => {
  it('renders project list with correct items', () => {
    // Arrange
    const projects = [
      { id: '1', name: 'Project A', status: 'active' },
      { id: '2', name: 'Project B', status: 'archived' },
    ];

    // Act
    render(<ProjectList projects={projects} />);

    // Assert
    expect(screen.getByText('Project A')).toBeInTheDocument();
    expect(screen.getByText('Project B')).toBeInTheDocument();
  });

  it('calls onSelect when project is clicked', async () => {
    // Arrange
    const onSelect = vi.fn();
    const projects = [{ id: '1', name: 'Project A', status: 'active' }];

    // Act
    render(<ProjectList projects={projects} onSelect={onSelect} />);
    await userEvent.click(screen.getByText('Project A'));

    // Assert
    expect(onSelect).toHaveBeenCalledWith('1');
  });

  it('renders empty state when no projects', () => {
    // Act
    render(<ProjectList projects={[]} />);

    // Assert
    expect(screen.getByText('No projects found')).toBeInTheDocument();
  });
});
```

**What to Test**
- ✅ Rendering with different props
- ✅ User interactions (click, type, submit)
- ✅ Conditional rendering (empty state, error state)
- ✅ Callbacks are called with correct arguments
- ✅ Form validation & submission

**What NOT to Test**
- ❌ Ant Design component behavior (already tested)
- ❌ React internals (hooks, reconciliation)
- ❌ Implementation details (only behavior matters)

### 3. Redux Store Testing

**Testing Reducers**
```typescript
import { projectSlice } from './projectSlice';

describe('projectSlice', () => {
  it('setProjects updates state', () => {
    // Arrange
    const initialState = { items: [], selected: null };
    const projects = [{ id: '1', name: 'Project A' }];

    // Act
    const newState = projectSlice.reducer(
      initialState,
      projectSlice.actions.setProjects(projects)
    );

    // Assert
    expect(newState.items).toEqual(projects);
  });
});
```

**Testing Selectors**
```typescript
import { useTypedSelector } from '@/services';

describe('project selectors', () => {
  it('selects active projects', () => {
    const state = {
      projects: {
        items: [
          { id: '1', status: 'active' },
          { id: '2', status: 'archived' },
        ],
      },
    };

    const activeProjects = selectActiveProjects(state);
    expect(activeProjects).toHaveLength(1);
  });
});
```

### 4. API Mocking (MSW or Mock Fetch)

**Setup API Mocks**
```typescript
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

const server = setupServer(
  http.get('/api/projects', () => {
    return HttpResponse.json([
      { id: '1', name: 'Project A' },
    ]);
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

it('fetches and displays projects', async () => {
  // Act
  render(<ProjectList />);

  // Assert
  await waitFor(() => {
    expect(screen.getByText('Project A')).toBeInTheDocument();
  });
});
```

### 5. End-to-End Tests (Playwright)

**E2E Test Structure**
```
WBS_FE/e2e_tests/
├── pages/
│   ├── LoginPage.ts          # Page Object Model
│   ├── ProjectListPage.ts
│   └── ProjectDetailPage.ts
├── tests/
│   ├── auth.spec.ts
│   ├── project-crud.spec.ts
│   └── wbs-tree.spec.ts
└── data/
    └── testData.ts
```

**Page Object Model**
```typescript
// LoginPage.ts
export class LoginPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('http://localhost:5173/en/login');
  }

  async login(email: string, password: string) {
    await this.page.fill('input[name="email"]', email);
    await this.page.fill('input[name="password"]', password);
    await this.page.click('button[type="submit"]');
  }

  async expectDashboard() {
    await expect(this.page).toHaveURL(/\/en\/dashboard/);
  }
}
```

**E2E Test Example**
```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('user can login and view projects', async ({ page }) => {
  // Arrange
  const loginPage = new LoginPage(page);

  // Act
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password123');

  // Assert
  await loginPage.expectDashboard();
  await expect(page.locator('text=My Projects')).toBeVisible();
});
```

### 6. Running Frontend Tests

**CLI Commands**
```bash
# Run all unit tests (Vitest)
npm run test

# Watch mode
npm run test:watch

# Coverage
npm run test:coverage

# Run E2E tests (Playwright)
npm run test:e2e

# E2E UI mode
npm run test:e2e:ui
```

### 7. Test Coverage Goals

**Targets**
- **Critical UI (forms, auth):** >= 80% coverage
- **Components:** >= 70% coverage
- **Utils:** >= 90% coverage (easy to test)
- **E2E coverage:** Critical user journeys (login, create, edit, delete)

---

## Shared Testing Practices

### 1. Test Naming
```
✅ GOOD
- `CreateProject_ValidInput_ReturnsSuccess`
- `UpdateTask_InvalidStatus_ThrowsException`
- `renders empty state when no items`

❌ BAD
- `test1`, `test2`
- `works correctly`
- `should work`
```

### 2. Test Data Builders
```typescript
// Backend
public class ProjectBuilder
{
    public static Project Create() => new Project 
    { 
        Id = Guid.NewGuid(),
        Name = "Test",
        CreatedAt = DateTime.UtcNow
    };
}

// Frontend
const createProject = (overrides = {}) => ({
  id: '1',
  name: 'Test Project',
  status: 'active',
  ...overrides,
});
```

### 3. Test Isolation
- Each test should be independent
- Use setup/teardown to clean state
- Mock external dependencies
- No test order dependencies

### 4. Skipping & Marking Tests

**Skip Temporarily**
```csharp
[Fact(Skip = "TODO: implement feature")]
public void TestFuture() { }
```

```typescript
it.skip('feature not implemented yet', () => {
  // Test
});
```

### 5. Performance Testing

**Backend Query Performance**
```csharp
[Fact]
public async Task GetProjects_LargeDataset_CompletesWithin500ms()
{
    // Seed 10,000 projects
    // ...

    var stopwatch = Stopwatch.StartNew();
    var result = await repository.GetProjectsAsync();
    stopwatch.Stop();

    Assert.True(stopwatch.ElapsedMilliseconds < 500);
}
```

**Frontend Rendering Performance**
```typescript
import { render } from '@testing-library/react';

test('renders large list without performance issues', () => {
  const largeList = Array.from({ length: 1000 }, (_, i) => ({
    id: String(i),
    name: `Item ${i}`,
  }));

  const { container } = render(<ProjectList projects={largeList} />);
  
  // Check render time via React DevTools Profiler
  expect(container.querySelectorAll('li')).toHaveLength(1000);
});
```

### 6. Debugging Tests

**Backend**
```bash
# Run with detailed output
dotnet test --logger "console;verbosity=detailed"

# Break on test failure
set BREAK_ON_FAILURE=1
```

**Frontend**
```bash
# Debug in browser
npm run test:debug

# Log to console
console.log('Debug:', value);
```

### 7. CI/CD Integration

**GitHub Actions Example**
```yaml
name: Tests

on: [push, pull_request]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-dotnet@v3
        with:
          dotnet-version: '10.0'
      - run: dotnet test --verbosity=detailed

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run test
      - run: npm run test:e2e
```

---

## Continuous Improvement

### Test Review Checklist
- [ ] Test name clearly describes what is being tested
- [ ] Test uses Arrange-Act-Assert pattern
- [ ] Test is independent and doesn't rely on test order
- [ ] Assertions are specific (not generic)
- [ ] No unnecessary mocking (keep tests realistic)
- [ ] Test data is clear and minimal
- [ ] Test covers both happy path and error cases

---

**Last Updated:** 2026-04-01  
**Evidence Source:** Phase 0-B Step 3 (`/setup.standards`)

<!-- Standards: Testing.md | Templates: test-plan, review-checklist -->
