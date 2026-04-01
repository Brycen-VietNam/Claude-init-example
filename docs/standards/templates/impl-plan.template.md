# Implementation Plan — <ticket-id>

**Ticket ID:** <ticket-id>  
**Title:** <title>  
**Assignee:** <name>  
**Estimated Time:** X hours  
**Status:** Planning / In Progress / Complete  

---

## Overview

Reference to spec-pack (<ticket-id>-spec.md). Describe high-level approach.

---

## Detailed Implementation Steps

### Step 1: [Setup / Database / Backend Service]
**What:** Describe what will be done  
**Why:** Why this step is necessary  
**Files to Create/Modify:**
- [ ] `WBS_BE/src/WBS.Domain/Entities/Resource.cs` (new)
- [ ] `WBS_BE/src/WBS.Infrastructure/Persistence/ResourceRepository.cs` (new)

**Code Example:**
```csharp
// Pseudo-code or actual implementation
public class Resource
{
    public Guid Id { get; init; }
    public string Name { get; set; }
}
```

**Testing:** Unit test for Resource entity validation  
**Estimated Time:** 1 hour  
**Blockers/Notes:** None

---

### Step 2: [Controller / API Endpoint]
**What:** Create POST /api/resource endpoint  
**Why:** Allow clients to create resources  
**Files to Create/Modify:**
- [ ] `WBS_BE/src/WBS.API/Controllers/ResourceController.cs` (new)
- [ ] `WBS_BE/src/WBS.Application/Features/Resources/CreateResourceCommand.cs` (new)

**Code Example:**
```csharp
[HttpPost]
[Authorize]
public async Task<IActionResult> Create([FromBody] CreateResourceCommand cmd)
{
    var result = await _service.CreateAsync(cmd);
    return CreatedAtAction(nameof(GetById), new { id = result.Id }, result);
}
```

**Testing:** Integration test for endpoint  
**Estimated Time:** 1.5 hours  
**Blockers/Notes:** Depends on Step 1

---

### Step 3: [Frontend Component]
**What:** Create ResourceForm component  
**Why:** Allow users to input resource data  
**Files to Create/Modify:**
- [ ] `WBS_FE/src/components/ResourceForm.tsx` (new)
- [ ] `WBS_FE/src/services/crud/resourceSlice.ts` (new)

**Code Example:**
```typescript
export const ResourceForm: React.FC<ResourceFormProps> = ({ onSubmit }) => {
  const [name, setName] = useState('');
  
  return (
    <form onSubmit={(e) => {
      e.preventDefault();
      onSubmit({ name });
    }}>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button type="submit">Create</button>
    </form>
  );
};
```

**Testing:** Unit test for form rendering and submission  
**Estimated Time:** 1.5 hours  
**Blockers/Notes:** Depends on Step 2 (API)

---

### Step 4: [Integration & Testing]
**What:** Connect all pieces, run full integration tests  
**Why:** Ensure end-to-end flow works correctly  
**Files to Modify:**
- [ ] `WBS_FE/e2e_tests/tests/resource-crud.spec.ts` (new)
- [ ] `WBS_BE/tests/WBS.IntegrationTests/ResourceControllerTests.cs` (new)

**Test Cases:**
- [ ] User can create resource via UI
- [ ] Resource appears in list after creation
- [ ] Error handling for duplicate names
- [ ] Validation errors display correctly

**Testing:** E2E tests pass, manual testing on staging  
**Estimated Time:** 1 hour  
**Blockers/Notes:** All previous steps must be complete

---

### Step 5: [Documentation & Code Review]
**What:** Update docs, prepare for code review  
**Why:** Share knowledge, ensure code quality  
**Files to Create/Modify:**
- [ ] `docs/architecture/key-flows.md` — Add flow for create resource
- [ ] `docs/standards/testing.md` — Add test examples
- [ ] Create pull request with description

**Documentation:**
```markdown
## Create Resource Flow
1. User fills ResourceForm
2. Form submits POST /api/resource
3. Backend validates input
4. Resource saved to database
5. Frontend updates store
6. List refreshes with new resource
```

**Code Review Checklist:**
- [ ] Follows coding standards
- [ ] Tests pass locally
- [ ] No console errors/warnings
- [ ] No hardcoded secrets
- [ ] Performance acceptable
- [ ] Accessibility checklist passed

**Testing:** Code review approved, all tests green  
**Estimated Time:** 1 hour  
**Blockers/Notes:** None

---

## File Structure

```
WBS_BE/
├── src/WBS.Domain/Entities/
│   └── Resource.cs [NEW]
├── src/WBS.Application/Features/Resources/
│   ├── CreateResourceCommand.cs [NEW]
│   ├── GetResourceQuery.cs [NEW]
│   └── ResourceValidator.cs [NEW]
├── src/WBS.Infrastructure/Persistence/
│   └── ResourceRepository.cs [NEW]
├── src/WBS.API/Controllers/
│   └── ResourceController.cs [NEW]
└── tests/WBS.IntegrationTests/
    └── ResourceControllerTests.cs [NEW]

WBS_FE/
├── src/components/
│   ├── ResourceForm.tsx [NEW]
│   └── ResourceList.tsx [NEW]
├── src/services/crud/
│   └── resourceSlice.ts [NEW]
└── e2e_tests/tests/
    └── resource-crud.spec.ts [NEW]
```

---

## Dependencies & Prerequisites

### Must Complete First
- [ ] Backend database setup (migrations)
- [ ] Authorization middleware in place

### External Dependencies
- None

---

## Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Validation logic incorrect | Medium | High | Add comprehensive unit tests before integration |
| Performance issue with large datasets | Low | High | Add database indexes, test with 1000+ records |
| Concurrent edit conflicts | Low | Medium | Implement optimistic locking or version checks |

---

## Testing Checklist

- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] All E2E tests pass
- [ ] Manual testing on Chrome, Firefox, Safari
- [ ] Manual testing on mobile (iOS, Android)
- [ ] Performance test (API < 500ms response time)
- [ ] Security review (no XSS, SQL injection, etc.)
- [ ] Accessibility review (keyboard nav, screen reader)

---

## Deployment Checklist

- [ ] Code reviewed and approved
- [ ] All tests pass in CI/CD
- [ ] Documentation updated
- [ ] Migration scripts tested on staging
- [ ] Secrets not exposed
- [ ] Rollback plan documented

---

## Post-Implementation

### Monitoring
- [ ] Error rate dashboard
- [ ] Performance metrics
- [ ] User feedback

### Future Improvements
- [ ] Bulk create resources
- [ ] Resource templates
- [ ] Resource versioning

---

## Time Tracking

| Step | Estimated | Actual | Notes |
|------|-----------|--------|-------|
| 1 | 1h | | |
| 2 | 1.5h | | |
| 3 | 1.5h | | |
| 4 | 1h | | |
| 5 | 1h | | |
| **Total** | **6h** | | |

---

**Last Updated:** YYYY-MM-DD  
**Completed By:** [name]  
**QA Sign-off:** [name]
