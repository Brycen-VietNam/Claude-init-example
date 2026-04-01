# Testing Rules — WBS-TOOL

**Project:** WBS-TOOL  
**Date:** 2026-04-01  
**Based on:** docs/standards/testing.md

---

## Core Testing Principles

### Test-Driven Development (TDD)
**MUST:** Write tests alongside code
- Unit tests for business logic
- Integration tests for APIs
- E2E tests for critical flows

**NEVER:** "Add tests later" (they rarely get added)

---

## Backend Testing (C# / xUnit)

### Unit Test Requirements

**MUST:**
- ✅ Test service layer business logic
- ✅ Use naming convention: `Method_Scenario_Result`
- ✅ Follow Arrange-Act-Assert pattern
- ✅ Mock external dependencies (repositories, services)
- ✅ Coverage >= 80% for critical logic

**NEVER:**
- ❌ Test trivial getters/setters
- ❌ Use generic test names (test1, test2)
- ❌ Mix multiple concerns in one test
- ❌ Sleep/delays in tests

**Example:**
```csharp
[Fact]
public async Task CreateProject_ValidInput_ReturnsProjectDto()
{
    // Arrange
    var command = new CreateProjectCommand("Test", "Desc");
    var mockRepo = new Mock<IProjectRepository>();
    var service = new ProjectService(mockRepo.Object);

    // Act
    var result = await service.CreateAsync(command);

    // Assert
    Assert.NotNull(result);
    Assert.Equal("Test", result.Name);
    mockRepo.Verify(r => r.AddAsync(It.IsAny<Project>()), Times.Once);
}

[Fact]
public async Task CreateProject_EmptyName_ThrowsException()
{
    // Arrange
    var command = new CreateProjectCommand("", "Desc");
    var mockRepo = new Mock<IProjectRepository>();
    var service = new ProjectService(mockRepo.Object);

    // Act & Assert
    await Assert.ThrowsAsync<ArgumentException>(() => service.CreateAsync(command));
}
```

### Integration Test Requirements

**MUST:**
- ✅ Test actual controller endpoints
- ✅ Use real test database (not mocked)
- ✅ Test full request → response flow
- ✅ Test HTTP status codes (201, 400, 401, 404, 500)
- ✅ Coverage >= 70% for endpoints

**Example:**
```csharp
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
    var createdResult = Assert.IsType<CreatedAtActionResult>(result);
    Assert.Equal(201, createdResult.StatusCode);
}

[Fact]
public async Task ProjectController_Create_InvalidInput_Returns400()
{
    // Similar setup...
    
    // Act
    var result = await controller.Create(invalidCommand);

    // Assert
    Assert.IsType<BadRequestResult>(result);
}
```

### Test Database Setup

**MUST:**
- ✅ Use in-memory database for tests
- ✅ Create fresh database for each test
- ✅ Clean up after each test

```csharp
public class TestDbContextFactory
{
    public static WbsDbContext CreateContext()
    {
        var options = new DbContextOptionsBuilder<WbsDbContext>()
            .UseInMemoryDatabase(Guid.NewGuid().ToString()) // Unique DB per test
            .Options;
        return new WbsDbContext(options);
    }
}

public class ProjectRepositoryTests : IAsyncLifetime
{
    private WbsDbContext _context = null!;

    public async Task InitializeAsync()
    {
        _context = TestDbContextFactory.CreateContext();
    }

    public async Task DisposeAsync()
    {
        await _context.DisposeAsync();
    }
}
```

### Running Tests

**Commands:**
```bash
# Run all tests
dotnet test

# Run specific test class
dotnet test --filter "FullyQualifiedName~ProjectServiceTests"

# With coverage
dotnet test /p:CollectCoverage=true

# Watch mode
dotnet watch test
```

---

## Frontend Testing (TypeScript / Vitest + Playwright)

### Unit Test Requirements

**MUST:**
- ✅ Test component rendering with different props
- ✅ Test user interactions (click, type, submit)
- ✅ Test conditional rendering (loading, error states)
- ✅ Test callbacks are called correctly
- ✅ Coverage >= 80% for components

**NEVER:**
- ❌ Test Ant Design or React internals
- ❌ Test implementation details (only behavior)
- ❌ Use shallow rendering instead of full render

**Example:**
```typescript
import { render, screen, fireEvent } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ProjectList } from './ProjectList';

describe('ProjectList', () => {
  it('renders with correct props', () => {
    const projects = [{ id: '1', name: 'Project A' }];
    render(<ProjectList projects={projects} />);
    expect(screen.getByText('Project A')).toBeInTheDocument();
  });

  it('calls onSelect when clicked', async () => {
    const onSelect = vi.fn();
    const projects = [{ id: '1', name: 'Project A' }];
    render(<ProjectList projects={projects} onSelect={onSelect} />);
    
    await userEvent.click(screen.getByText('Project A'));
    expect(onSelect).toHaveBeenCalledWith('1');
  });

  it('renders empty state when no projects', () => {
    render(<ProjectList projects={[]} />);
    expect(screen.getByText('No projects found')).toBeInTheDocument();
  });
});
```

### Redux Testing

**MUST:**
- ✅ Test reducers separately
- ✅ Test selectors for correct state extraction
- ✅ Test async thunks with mock API

```typescript
import { projectSlice } from './projectSlice';

describe('projectSlice', () => {
  it('setProjects updates state', () => {
    const initialState = { items: [], selected: null };
    const projects = [{ id: '1', name: 'Test' }];

    const newState = projectSlice.reducer(
      initialState,
      projectSlice.actions.setProjects(projects)
    );

    expect(newState.items).toEqual(projects);
  });
});
```

### E2E Test Requirements (Playwright)

**MUST:**
- ✅ Test critical user journeys (login, create, edit, delete)
- ✅ Use Page Object Model pattern
- ✅ Test on multiple browsers
- ✅ Coverage: All critical flows

**Example:**
```typescript
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test('user can login and create project', async ({ page }) => {
  // Arrange
  const loginPage = new LoginPage(page);

  // Act
  await loginPage.goto();
  await loginPage.login('user@test.com', 'password');

  // Assert
  await expect(page).toHaveURL(/\/en\/dashboard/);
  await expect(page.locator('text=My Projects')).toBeVisible();
});
```

### Running Tests

**Commands:**
```bash
# Unit tests
npm run test

# Watch mode
npm run test:watch

# Coverage
npm run test:coverage

# E2E tests
npm run test:e2e

# E2E UI mode
npm run test:e2e:ui
```

---

## Test Naming Convention

**Format:** `Method_Scenario_Result` or `should_description`

**Examples:**
```
✅ GOOD
- CreateProject_ValidInput_ReturnsId
- CreateProject_DuplicateName_ThrowsException
- UpdateTaskStatus_InvalidStatus_ThrowsException
- renders empty state when no items
- calls onSelect when item clicked

❌ BAD
- test1, test2, test3
- works correctly
- should work
```

---

## Test Data & Fixtures

**MUST:**
- ✅ Use test data builders/factories
- ✅ Create minimal, realistic test data
- ✅ Use named constants for magic values

**Example:**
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

---

## Test Isolation Rules

**MUST:**
- ✅ Each test is independent
- ✅ No test order dependencies
- ✅ Setup/teardown in place
- ✅ Fresh data for each test

**NEVER:**
- ❌ Share test data between tests
- ❌ Rely on test execution order
- ❌ Sleep/delays for synchronization
- ❌ Global test state

---

## Code Coverage Requirements

### Target Coverage by Component

| Component | Target | Examples |
|-----------|--------|----------|
| Critical business logic | >= 90% | Auth, transactions, WBS operations |
| Services | >= 80% | Create, update, delete operations |
| Repositories | >= 70% | Query logic, filtering |
| Controllers | >= 60% | HTTP contract, done by integration tests |
| Frontend components | >= 80% | User interactions, rendering |
| Frontend utils | >= 90% | Helpers, formatters |

### Coverage Tools

**Backend:**
```bash
dotnet test /p:CollectCoverage=true
# Generates OpenCover report
```

**Frontend:**
```bash
npm run test:coverage
# Generates Istanbul report
```

---

## Debugging Tests

**Backend:**
```bash
# Run with detailed output
dotnet test --logger "console;verbosity=detailed"

# Debug in IDE
# Set breakpoint, run test with debugger
```

**Frontend:**
```bash
# Debug in browser
npm run test:debug

# Log to console
console.log('Debug:', value);
```

---

## CI/CD Test Integration

**MUST:**
- ✅ Run all tests before merge
- ✅ Fail build if tests fail
- ✅ Report coverage metrics
- ✅ Block merge if coverage < target

**GitHub Actions Example:**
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

## Test Review Checklist

- [ ] Test name clearly describes what is tested
- [ ] Test follows Arrange-Act-Assert pattern
- [ ] Test is independent (no order dependencies)
- [ ] Assertions are specific (not generic)
- [ ] Test data is minimal and realistic
- [ ] Happy path and error paths tested
- [ ] No unnecessary mocking (keep tests realistic)
- [ ] Test coverage >= target percentage

---

**Last Updated:** 2026-04-01  
**Evidence Source:** docs/standards/testing.md

<!-- Rules: 40-testing.md | Standards: docs/standards/testing.md -->
