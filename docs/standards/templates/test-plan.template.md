# Test Plan — <ticket-id>

**Ticket ID:** <ticket-id>  
**Title:** <title>  
**Test Lead:** <name>  
**Status:** Draft / In Progress / Complete  

---

## Test Scope

Reference to spec-pack. What features are being tested?

- [ ] Feature A (Create resource)
- [ ] Feature B (Update resource)
- [ ] Feature C (Delete resource)

### Out of Scope
- [ ] Legacy features
- [ ] Performance testing (separate engagement)

---

## Test Strategy

### Test Types

**Unit Tests**
- Focus: Service logic, domain rules, validators
- Framework: xUnit (backend), Vitest (frontend)
- Coverage target: >= 80%

**Integration Tests**
- Focus: Controller endpoints, database interaction
- Framework: xUnit with test database
- Coverage target: >= 70%

**E2E Tests**
- Focus: Critical user journeys
- Framework: Playwright
- Coverage target: All critical flows

**Manual Testing**
- Focus: UI/UX, cross-browser, accessibility
- Devices: Desktop (Windows, Mac), Mobile (iOS, Android)
- Browsers: Chrome, Firefox, Safari

---

## Unit Test Cases

### Backend (C#)

#### Service: CreateResourceService

| Test Name | Input | Expected Output | Pass/Fail |
|-----------|-------|-----------------|-----------|
| ValidInput_ReturnsResourceId | Valid name, description | Resource created, ID returned | [ ] |
| EmptyName_ThrowsException | Empty name | ArgumentException | [ ] |
| DuplicateName_ThrowsException | Existing name | DuplicateResourceException | [ ] |
| LongDescription_Truncated | Description > 1000 chars | Truncated to 1000 | [ ] |

### Frontend (TypeScript)

#### Component: ResourceForm

| Test Name | Action | Expected Result | Pass/Fail |
|-----------|--------|-----------------|-----------|
| RenderForm | Mount component | Form inputs visible | [ ] |
| ValidateOnBlur | Blur empty name | Error message shown | [ ] |
| SubmitDisabledInvalid | Submit with empty fields | Button disabled | [ ] |
| SubmitCallsCallback | Click submit with valid data | onSubmit called with data | [ ] |

---

## Integration Test Cases

### Backend

#### Endpoint: POST /api/resource

| Scenario | Request | Expected Response | Status |
|----------|---------|-------------------|--------|
| Valid create | `{ "name": "Test" }` | Resource object + id | 201 Created |
| Duplicate name | `{ "name": "Duplicate" }` | Error message | 409 Conflict |
| Invalid authorization | No JWT token | Error message | 401 Unauthorized |
| Validation error | `{ "name": "" }` | Validation errors | 400 Bad Request |

#### Database: ResourceRepository

| Operation | Input | Expected Result | Pass/Fail |
|-----------|-------|-----------------|-----------|
| Add | Valid resource | Row inserted, ID generated | [ ] |
| GetById | Valid ID | Resource returned | [ ] |
| Update | Valid resource + ID | Row updated | [ ] |
| Delete | Valid ID | Row deleted | [ ] |

### Frontend

#### Page: ResourceListPage

| Scenario | Action | Expected Result | Status |
|----------|--------|-----------------|--------|
| Load list | Mount component | Resources loaded from API | [ ] |
| Create new | Click "New" → fill form → submit | Resource added to list | [ ] |
| Edit item | Click "Edit" → change name → save | List updated | [ ] |
| Delete item | Click "Delete" → confirm | Item removed from list | [ ] |

---

## E2E Test Cases

### Critical User Journey: Create & Edit Resource

**Preconditions:**
- User logged in
- On Resources page

**Steps:**
1. Click "Create Resource" button
2. Enter name: "Test Resource"
3. Enter description: "Test description"
4. Click "Create"
5. Verify resource appears in list
6. Click "Edit" on new resource
7. Change name to "Updated Resource"
8. Click "Save"
9. Verify list updated

**Expected Result:** Resource created and updated successfully

**Test Script (Playwright):**
```typescript
test('user can create and edit resource', async ({ page }) => {
  // Navigate to resources
  await page.goto('http://localhost:5173/en/resources');
  
  // Create
  await page.click('button:has-text("Create Resource")');
  await page.fill('input[name="name"]', 'Test Resource');
  await page.fill('textarea[name="description"]', 'Test description');
  await page.click('button[type="submit"]');
  
  // Verify created
  await expect(page.locator('text=Test Resource')).toBeVisible();
  
  // Edit
  await page.click('button:has-text("Edit")');
  await page.fill('input[name="name"]', 'Updated Resource');
  await page.click('button[type="submit"]');
  
  // Verify updated
  await expect(page.locator('text=Updated Resource')).toBeVisible();
});
```

---

## Manual Testing Checklist

### Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)

### Device Testing
- [ ] Windows desktop (1920x1080)
- [ ] Mac desktop (1440x900)
- [ ] iPhone (375x667)
- [ ] Android (375x667)
- [ ] Tablet (768x1024)

### Accessibility Testing
- [ ] Keyboard navigation (Tab, Enter, Esc)
- [ ] Screen reader (NVDA, JAWS, VoiceOver)
- [ ] Color contrast (WCAG AA minimum)
- [ ] Focus indicators visible

### Performance Testing
- [ ] Page load time < 3s
- [ ] API response time < 500ms
- [ ] No memory leaks (DevTools)
- [ ] No console errors/warnings

---

## Defect Reporting

### Bug Found Template
```
Title: [Component] Issue description
Severity: Critical / High / Medium / Low
Steps to Reproduce:
1. Step 1
2. Step 2
Expected Result: X
Actual Result: Y
Environment: Windows 10, Chrome 90
Attachment: Screenshot
```

### Defect Severity
- **Critical:** Blocks functionality, data loss, security issue
- **High:** Major feature broken, workaround difficult
- **Medium:** Feature works but with limitation
- **Low:** Minor cosmetic issue, no impact

---

## Test Environment Setup

### Backend
```bash
# Start test database
docker-compose -f docker-compose.test.yml up

# Run tests
dotnet test --logger "console;verbosity=detailed"
```

### Frontend
```bash
# Start dev server
npm run dev

# Run unit tests
npm run test

# Run E2E tests
npm run test:e2e
```

---

## Test Execution Log

| Date | Test Type | Passed | Failed | Notes |
|------|-----------|--------|--------|-------|
| 2026-04-01 | Unit | 25 | 0 | All passing |
| 2026-04-01 | Integration | 18 | 2 | Bug #123, #124 |
| 2026-04-01 | E2E | 8 | 1 | Mobile Safari issue |
| 2026-04-01 | Manual | All | - | Cross-browser OK |

---

## Bugs Found

| ID | Title | Severity | Status | Fix |
|----|-------|----------|--------|-----|
| 123 | Empty list not showing message | Medium | Resolved | [PR #45] |
| 124 | Create fails on duplicate name | High | Resolved | [PR #46] |

---

## Test Sign-Off

- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] All E2E tests pass
- [ ] Manual testing complete
- [ ] No critical bugs remaining
- [ ] Performance acceptable
- [ ] Accessibility requirements met

**QA Approved By:** [name]  
**Date:** YYYY-MM-DD
